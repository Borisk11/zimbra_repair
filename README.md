# Recovering Zimbra After a Crash: Repairing the Database and Restoring "Missing" Emails

A practical walkthrough for recovering a Zimbra mail server after a failure: diagnosing a corrupted `mail_item` database, finding orphaned messages in `store`, deduplicating, importing with correct UTF-8, fixing `Missing Blob` errors, and rebuilding the search index.

> **Important:** These commands were used in a real recovery. Domains, addresses, and data in examples are anonymized. Make backups and verify every command in your own environment before running it.

*[Русская версия](README.ru.md)*

## Scenario

A **Zimbra OSE 8.8.15** server on **Ubuntu 16.04** suffered a crash. The server would not come up, so we had to restore mail service first and then bring back messages that no longer appeared in mailboxes.

This document covers the full path:

- bringing the server and MySQL/MariaDB back up (InnoDB recovery);
- repairing damaged tables;
- restoring mailbox counters and system folders;
- finding messages that exist in `store` but are missing from `mail_item`;
- deduplication and safe import;
- fixing `Missing Blob`;
- rebuilding the search index.

---

## Step 0. Bring the Server Up and Repair the MySQL Database

The failure showed up as services not starting: `mysqld` crashed at startup, logs filled with corruption errors, and mail was down.

### 0.1. Stop All Services

```bash
sudo su - zimbra -c "zmcontrol stop"

# make sure no zombie processes remain
ps aux | grep -E 'mysqld|java' | grep -v grep
```

MySQL in Zimbra is started by a separate script, so killing it through `zmcontrol` may not be enough. If processes remain:

```bash
sudo pkill -9 mysqld_safe
sudo pkill -9 mysqld
```

### 0.2. First Start and Diagnostics

```bash
sudo su - zimbra -c "mysqladmin ping" 2>&1
tail -200 /opt/zimbra/log/mysql_error.log
```

If `mysqld` trips over InnoDB at startup (`redo/undo log` errors, `page corruption`, `ibdata` issues), the database will not come up normally. For this case MySQL has an emergency mode: `innodb_force_recovery`. It makes InnoDB handle damaged pages more permissively instead of crashing.

### 0.3. Emergency Mode: `innodb_force_recovery`

Levels 1-6 control how aggressively InnoDB ignores corruption. Start with the lowest (1) and increase only if the server still does not start:

| Level | Behavior | Risk |
|---:|---|---|
| 1 | Continue after lost/corrupted redo log pages | Low |
| 2 | Do not run background operations | **No writes allowed** |
| 3 | Do not roll back transactions (uncommitted changes are accepted) | Medium |
| 4 | Do not calculate table statistics | Read-only mode |
| 5 | Do not check undo logs | High |
| 6 | Do not read redo logs from file | Most aggressive mode |

Simple rule: go up to the level where `mysqld` starts, and do not go higher than necessary. Level 4 and above is effectively read-only: no writes, no normal operation, use it only to dump data.

```bash
# add to the [mysqld] section in the config
sudo su - zimbra -c "sed -i '/\[mysqld\]/a innodb_force_recovery=1' /opt/zimbra/conf/my.cnf"

# manual start with the same config
sudo su - zimbra -c "/opt/zimbra/common/bin/mysqld_safe --defaults-file=/opt/zimbra/conf/my.cnf &" 2>&1
tail -100 /opt/zimbra/log/mysql_error.log
```

**Note about paths:** the `mysqld` binary is in `/opt/zimbra/common/bin`, data in `/opt/zimbra/db/data`, config in `/opt/zimbra/conf/my.cnf`, socket in `/opt/zimbra/data/tmp/mysql/mysql.sock`. Sometimes startup fails because of path or data-directory permission mismatches.

### 0.4. Once It Starts, Dump Immediately

In emergency mode, do only the dump and keep actions to a minimum. Dump all databases so you can repair a copy:

```bash
sudo su - zimbra -c "mysqldump --default-character-set=utf8 --all-databases > /opt/zimbra/backup/after_recovery.sql" 2>&1
du -sh /opt/zimbra/backup/after_recovery.sql
```

### 0.5. Repair Tables: What Was Damaged and How We Fixed It

The Zimbra database is mixed: system tables (`mysql.*`, `zimbra.*` without large payloads) and mail tables (`mboxgroup*`). After restoring from backup and supplementing with the emergency start, some tables failed checks.

Inventory the damage:

```bash
# check all tables in all databases
sudo su - zimbra -c "mysqlcheck -u root -p --all-databases" 2>&1 | grep -E 'error|corrupt|OK' | head -50

# target a specific mail DB; mail_item is usually the most problematic
sudo su - zimbra -c "mysqlcheck -u root -p mboxgroup11 mail_item" 2>&1
```

Many InnoDB errors are fixed not by "repair in place" (like MyISAM) but by recreating the table. A practical method is to create an empty table with the same structure and copy data over, skipping bad rows:

```sql
CREATE TABLE mail_item_new LIKE mail_item;
INSERT IGNORE INTO mail_item_new SELECT * FROM mail_item;

-- decide based on how many rows were lost
SELECT COUNT(*) FROM mail_item_new;
SELECT COUNT(*) FROM mail_item;

DROP TABLE mail_item;
RENAME TABLE mail_item_new TO mail_item;
```

For MyISAM tables, built-in repair is enough (`mysqlcheck -r` / `myisamchk`). For InnoDB that usually does not work; use dump+recreate or restore from backup.

You can also run a direct check:

```bash
sudo su - zimbra -c "mysql -e 'CHECK TABLE mail_item; REPAIR TABLE mail_item;'" mboxgroup11 2>&1
```

### 0.6. Return MySQL to Normal Mode (Before Fixing Mailboxes!)

Everything after this point (counters, folders, message restoration) should be done on a normally running MySQL, after the dump and table repairs.

```bash
# remove innodb_force_recovery from config
sudo su - zimbra -c "sed -i '/innodb_force_recovery/d' /opt/zimbra/conf/my.cnf"

# clean restart
sudo su - zimbra -c "zmcontrol restart" 2>&1
sudo su - zimbra -c "zmcontrol status"

# confirm MySQL is healthy
sudo su - zimbra -c "mysqladmin ping"
```

**Order matters:** if you change counters and folders while still in high `innodb_force_recovery` mode, you risk conflicts and losing changes on restart. Bring MySQL up normally first, run sanity checks, then fix specific mailboxes.

### 0.7. Mailboxes With a Broken ID Counter

After repairing the database, some mailboxes could neither send nor receive mail: outgoing messages got stuck, new messages did not arrive.

Typical cause: the mailbox table stores `item_id_checkpoint` (the next free item id). During recovery it can become lower than ids already present. Zimbra then hits id conflicts.

```bash
# compare checkpoint with actual max id
sudo su - zimbra -c "mysql --default-character-set=utf8 mboxgroup11 -t -e \
 \"SELECT mailbox_id, item_id_checkpoint FROM mailbox WHERE mailbox_id=11; \
   SELECT MAX(id) AS max_id FROM mail_item WHERE mailbox_id=11\""
```

Fix: raise the checkpoint above the real maximum (with headroom):

```bash
sudo su - zimbra -c "mysql mboxgroup11 -e \"
UPDATE mailbox SET item_id_checkpoint = 300000 WHERE mailbox_id=11;
SELECT mailbox_id, item_id_checkpoint FROM mailbox WHERE mailbox_id=11;\""
```

> Sometimes a similar check is needed not only in `mboxgroup*` but also in the shared `mailbox` table in the `zimbra` database (check by the specific mailbox id).

If the symptom remains, check system folders (step 0.8): mail delivery depends on them.

### 0.8. Mailboxes Missing System Folders

Another finding: mailboxes where `mail_item` had no rows with `type=1` (folders such as Inbox, Sent, Drafts, Trash). Without them, the mailbox cannot receive or display mail.

Diagnosis:

```bash
# count items by type
sudo su - zimbra -c "mysql mboxgroup11 -t -e \
 \"SELECT type, COUNT(*) FROM mail_item WHERE mailbox_id=11 GROUP BY type\""
# if there are no type=1 rows, folders are missing
```

Fix: recreate system folders. Folders must have specific ids (1..17) and correct parent relationships, so do not invent them; copy a template from a healthy mailbox in another database and adjust `uuid` and `mailbox_id`.

```bash
# take folder rows from a healthy mailbox, e.g. mailbox 129 in mboxgroup29
sudo su - zimbra -c "mysql mboxgroup29 -N -e \\
 \"SELECT id,name,parent_id,folder_id,flags,metadata FROM mail_item \\
   WHERE mailbox_id=129 AND type=1\""
```

Example insert (substitute real `metadata/date/uuid` values):

```sql
INSERT INTO mail_item (mailbox_id,id,type,parent_id,folder_id,date,size,
  unread,flags,subject,name,metadata,mod_metadata,mod_content,change_date,uuid)
VALUES
  (11,1,1,NULL,NULL,<date>,0,0,0,NULL,'USER_ROOT','<metadata>',1,1,<date>,'<new_uuid>'),
  (11,2,1,1,2,<date>,0,0,0,NULL,'Inbox','<metadata>',1,1,<date>,'<new_uuid>'),
  -- ...
;
```

In our case, missing ids (`1,2,3,4,5,6,7,8,9,10,11,13,14,15,16,17`) were computed as the difference between the standard set and existing folder ids. After restoring folders, verify the mailbox can receive mail and shows folders in webmail.

### 0.9. What This Achieved and How the Main Problem Surfaced

The server was back: MySQL started, mail flowed in and out. But during recovery we found that the repaired database was "younger" than the actual `store` state.

The `mail_item` table in `mboxgroup*` did not contain records for all messages: some rows were missing or were lost during table recreation. The message blob files in `store` were still there.

The rest of this guide is about finding those orphaned messages and restoring their database records.

---

## Symptoms and Problem Statement

After the crash, some mailboxes "lost" messages: they were missing from webmail, IMAP, and search. At the same time, files were present in `store`.

**Diagnosis:** `mail_item` rows in one of the `mboxgroup*` databases were damaged or partially lost, but blob files were intact.

**Goal:** restore messages to the database without losing content and without creating duplicates.

## How Zimbra Stores Mail

Each message is a physical file in `store` and a row in `mail_item` in a `mboxgroup*` database.

File layout:

```text
store/0/<mailbox_id>/msg/<dir>/<item_id>-<mod>.msg
dir = item_id // 4096
```

Example: `262540-696006.msg` is located in directory `64`.

Important `mail_item` fields:

| Field | Purpose |
|---|---|
| `type` | `1` folder, `4` conversation, `5` message |
| `folder_id`, `index_id`, `imap_id` | Links/identifiers |
| `date`, `size` | Date and size |
| `blob_digest` | Content checksum (SHA-256, base64) |
| `mod_content`, `mod_metadata` | Change counters; `mod_content` must match the number in the file name |
| `metadata` | bencode dictionary with message metadata |

## Diagnosis: File Exists, DB Row Does Not

Run queries as the `zimbra` user (or via `sudo su - zimbra`).

First, inspect what the mailbox has in DB:

```bash
sudo su - zimbra -c "mysql mboxgroup11 -N -e \"SELECT id,type,folder_id FROM mail_item WHERE mailbox_id=11\""
```

Then inventory `store`: list `<id>-<mod>.msg` files. A message is considered missing if the file exists but there is no matching `type=5` row with that `id` (or same content hash) in DB.

## Collect the "Missing" Messages

A script scans `store` and exports candidates to TSV (`id`, `mod`, `from`, `to`, `subject`, `date`, `size`, `sha16`, dir, path).

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
import os, hashlib, re, email.header, email.utils

MID = sys.argv[1]
# ... walk /opt/zimbra/store/0/<MID>/msg, find .msg files, read headers
```

**Environment caveat:** the server was Ubuntu 16.04 / Zimbra 8 with system Python 3.5.2. When printing non-ASCII, always set `PYTHONIOENCODING=utf-8`, otherwise it crashes on Cyrillic:

```bash
PYTHONIOENCODING=utf-8 /usr/bin/python3 report_missing.py 11 > restore_11.tsv
```

## Deduplication: Do Not Create Duplicates

Among candidates there are many repeats: the same message delivered twice (time zones, forwarding, retries).

Dedup key:

- normalized `From` (no spaces/quotes/`<>`, lowercase);
- normalized `To` (same);
- subject lowercased with collapsed whitespace;
- date as absolute time (`email.utils.parsedate_tz` + `mktime_tz`).

Example: `14:27 +0200` and `15:27 +0300` are the same message. In our case, ~7900 duplicates out of ~19500 candidates.

```python
def norm_addr(s):
    return re.sub(r'[\\s<>"\']+', '', (s or '').lower())

def epoch(date_str):
    t = email.utils.parsedate_tz(date_str)
    return email.utils.mktime_tz(t) if t else None

key = (norm_addr(frm), norm_addr(to), re.sub(r'\s+', ' ', subj).lower(), epoch(date))
```

## Filtering by Relevance

Before restoring, filter out junk and irrelevant messages:

- exclude subjects starting with `[SPAM]`;
- exclude service mailboxes (for example, `billing@example.ru`);
- match not only `To`, but also `Cc`.

Read `To/Cc` from the `.msg` files themselves, not from a summary report:

- `Cc/To` headers can be folded across lines; unfold before parsing;
- a message may be addressed to the user only via `Received: ... for <user@example.ru>` (typical Bcc case) — keep these too;
- subjects may be RFC2047-encoded (`base64`/`quoted-printable`, UTF-8) — decode with `decode_header` / `make_header`.

```python
# unfold folded headers
txt = re.sub(r'\n[ \t]+', ' ', txt)

# keep only messages actually addressed to user@example.ru
if 'user@example.ru' in ' '.join([hdr_from, hdr_to, hdr_cc]).lower() \
   or re.search(r'for <user@example\.ru>', hdr_received):
    keep(c)
```

## Generate SQL for `mail_item` Inserts

Take selected `.msg` files and generate `INSERT` statements: extract `From/To/Subject/Date`, compute SHA-256, build bencode metadata, and choose the folder (`Inbox/2` or `Sent/5` if the sender is the mailbox itself).

```sql
INSERT INTO mail_item
 (mailbox_id,id,type,parent_id,folder_id,index_id,imap_id,date,size,
  locator,blob_digest,unread,flags,tags,sender,recipients,subject,
  metadata,mod_metadata,mod_content,change_date,uuid)
VALUES (11,262540,5,NULL,2,262540,262540,<ts>,<size>,
  1,'<digest>',0,0,0,'<sender>','<recip>','<subject>',
  '<meta>',1,1,<ts>,NULL);
```

> **Encoding is critical.** Load with:

```bash
mysql --default-character-set=utf8 mboxgroup11 < /tmp/restore_11.sql
```

The SQL file must be saved as UTF-8 (use `encoding="utf-8"` when generating).

## The "Missing Blob for item N" Symptom

After inserting rows, some messages do not open in UI. The cause is usually not a missing file, but metadata mismatch.

### Cause 1: `mod_content`

If you inserted a row with `mod_content=1` but the file is named `<id>-<real_mod>.msg`, Zimbra looks up the file by `mod_content` and cannot find it.

Fix: set the real number from the file name:

```sql
UPDATE mail_item SET mod_content=696006 WHERE mailbox_id=11 AND id=262540;
```

### Cause 2: `blob_digest`

If the digest was computed/stored incorrectly (for example, base64 was mangled) or does not match the actual file SHA-256, Zimbra treats the blob as invalid and shows `Missing Blob`.

Fix: recompute digest from the file and update:

```python
import hashlib, base64

d = base64.b64encode(hashlib.sha256(open(path, 'rb').read()).digest()).decode()
```

```sql
UPDATE mail_item SET blob_digest='...' WHERE mailbox_id=11 AND id=<id>;
```

**Validation rule:** SHA-256 base64 is standard base64. Compare with the value computed from the actual file, not by eye.

## Rebuild the Search Index (`zmprov rim`)

After DB fixes, rebuild the mailbox index. Sometimes it helps to remove the old index first:

```bash
sudo su - zimbra -c "rm -rf /opt/zimbra/index/0/11"
sudo su - zimbra -c "zmprov rim user@example.ru start"
sudo su - zimbra -c "zmprov rim user@example.ru status"
# wait until status becomes idle
```

For a large mailbox (hundreds of thousands of messages), `rim` takes noticeable time. Check status until `idle`.

## Verify the Result

```sql
mysql --default-character-set=utf8mb4 mboxgroup11 -t -e \
  "SELECT COUNT(*) FROM mail_item WHERE mailbox_id=11 AND type=5 AND id>=<start_id>"

mysql --default-character-set=utf8mb4 mboxgroup11 -t -e \
  "SELECT id,folder_id,sender,subject,mod_content FROM mail_item WHERE mailbox_id=11 AND id=262540"
```

Success criteria:

- rows are present in DB;
- `sender/subject` are readable (no mojibake);
- `mod_content` matches the number in the file name;
- `blob_digest` matches the file SHA-256;
- the message opens in webmail;
- search finds the message after `rim`.

## Field Notes (Battle-Tested Pitfalls)

- Do not run recovery as a regular user; Zimbra MySQL uses `/opt/zimbra/data/tmp/mysql/mysql.sock`.
- `PYTHONIOENCODING=utf-8` is required for Python 3.5 on Ubuntu 16.04 when output contains non-ASCII.
- Load SQL with `mysql --default-character-set=utf8`; save the SQL file as UTF-8.
- `store` layout: `store/0/<mbox_id>/msg/(item_id//4096)/<item_id>-<mod>.msg`.
- Do not read only the first header line — unfold folded `Cc/To` headers and check `Received: for <addr>` (Bcc).
- Dedup key must use absolute time, not a date string with timezone text.
- `mod_content` in `mail_item` must match the number in the file name.
- `blob_digest` is standard base64(SHA-256 of the file), without manual text "fixes".

## Outcome

Messages returned to mailboxes, search worked, no duplicates were created, Cyrillic was preserved. The key was a careful dedup key (`From, To, Subject, UTC time`), consistent encoding at every stage, and matching two `mail_item` fields against the real blob file: `mod_content` and `blob_digest`.
