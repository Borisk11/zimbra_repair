# Восстановление Zimbra после сбоя: лечим базу и возвращаем «потерянные» письма

*[English version](README.md)*

Практический разбор восстановления почтового сервера Zimbra после аварии: диагностика повреждённой базы `mail_item`, поиск «осиротевших» писем в `store`, дедупликация, импорт с корректным UTF-8, лечение ошибки `Missing Blob` и пересборка индекса.

> **Важно:** команды проверены в реальной восстановительной работе. Домены, адреса и данные в примерах анонимизированы. Перед выполнением делайте резервные копии и проверяйте команды в своей среде.

## Сценарий

Почтовый сервер **Zimbra OSE 8.8.15** на **Ubuntu 16.04** пережил аварию. Сервер не поднимался, пришлось восстанавливать работоспособность почты, а затем возвращать письма, которые не отобразились в ящиках.

В статье — весь путь:

- оживление сервера и базы MySQL/MariaDB (InnoDB recovery);
- починка повреждённых таблиц;
- восстановление счётчиков и системных папок ящиков;
- поиск писем, которые есть в `store`, но отсутствуют в `mail_item`;
- дедупликация и безопасный импорт;
- лечение `Missing Blob`;
- пересборка поискового индекса.

---

## Шаг 0. Оживляем сервер и лечим базу MySQL

Авария проявилась тем, что сервисы не стартовали: `mysqld` падал на старте, журналы росли с ошибками повреждения, почта стояла.

### 0.1. Останавливаем все службы

```bash
sudo su - zimbra -c "zmcontrol stop"

# убеждаемся, что не осталось процессов-зомби
ps aux | grep -E 'mysqld|java' | grep -v grep
```

MySQL в Zimbra запускается отдельным сценарием, и просто «убить» его через `zmcontrol` может быть недостаточно. Если процессы остались:

```bash
sudo pkill -9 mysqld_safe
sudo pkill -9 mysqld
```

### 0.2. Первый запуск и диагностика

```bash
sudo su - zimbra -c "mysqladmin ping" 2>&1
tail -200 /opt/zimbra/log/mysql_error.log
```

Если `mysqld` при старте спотыкается об InnoDB (ошибки про `redo/undo log`, `page corruption`, `ibdata`), штатно база не поднимется. Для этого случая в MySQL есть аварийный режим `innodb_force_recovery`. Он заставляет InnoDB обрабатывать повреждённые страницы «сносно» вместо перезапуска.

### 0.3. Аварийный режим: `innodb_force_recovery`

Уровни 1–6 задают, насколько агрессивно InnoDB игнорирует повреждения. Начинаем с минимального (1) и повышаем, если сервер не стартует:

| Уровень | Что делает | Риск |
|---:|---|---|
| 1 | Продолжать при наличии потерянных/повреждённых страниц redo-лога | Низкий |
| 2 | Не выполнять фоновые операции | **Нельзя писать данные** |
| 3 | Не откатывать транзакции (uncommitted-изменения принимаются) | Средний |
| 4 | Не вычислять статистику по таблицам | Режим «только чтение» |
| 5 | Не проверять undo-логи | Высокий |
| 6 | Не читать логи повторения из файла | Самый грубый режим |

Правило простое: поднимаемся до той ступени, где `mysqld` стартует, а ниже стараемся не опускаться дальше. Уровень 4 и выше — режим «только чтение»: никакой записи, никакой штатной работы, только выгрузка данных.

```bash
# в конфиг добавляем в секцию [mysqld]
sudo su - zimbra -c "sed -i '/\[mysqld\]/a innodb_force_recovery=1' /opt/zimbra/conf/my.cnf"

# ручной запуск mysqld_safe с тем же конфигом
sudo su - zimbra -c "/opt/zimbra/common/bin/mysqld_safe --defaults-file=/opt/zimbra/conf/my.cnf &" 2>&1
tail -100 /opt/zimbra/log/mysql_error.log
```

**Замечание про пути:** бинарник `mysqld` лежит в `/opt/zimbra/common/bin`, данные — в `/opt/zimbra/db/data`, конфиг — `/opt/zimbra/conf/my.cnf`, сокет — `/opt/zimbra/data/tmp/mysql/mysql.sock`. Иногда сервер не стартует из-за несовпадения путей или прав на каталог данных.

### 0.4. Поднялись — сразу снимаем дамп

В аварийном режиме делаем только выгрузку, минимум действий. Снимаем дампы всех баз, чтобы дальше чинить уже на копии:

```bash
sudo su - zimbra -c "mysqldump --default-character-set=utf8 --all-databases > /opt/zimbra/backup/after_recovery.sql" 2>&1
du -sh /opt/zimbra/backup/after_recovery.sql
```

### 0.5. Чинка таблиц: что было повреждено и как лечили

Zimbra-база смешанная: системные таблицы (`mysql.*`, `zimbra.*` без больших данных) и почтовые `mboxgroup*`. После восстановления из бэкапа и дополнения аварийным запуском часть таблиц не проходила проверки.

Инвентаризация повреждений:

```bash
# проверка всех таблиц всех БД
sudo su - zimbra -c "mysqlcheck -u root -p --all-databases" 2>&1 | grep -E 'error|corrupt|OK' | head -50

# точечно по конкретной почтовой базе, mail_item — самое проблемное место
sudo su - zimbra -c "mysqlcheck -u root -p mboxgroup11 mail_item" 2>&1
```

Многие ошибки InnoDB лечатся не «починкой» на месте (как у MyISAM), а пересозданием таблицы. Рабочий приём — создать пустую копию структуры и перелить данные, отбрасывая битые строки:

```sql
CREATE TABLE mail_item_new LIKE mail_item;
INSERT IGNORE INTO mail_item_new SELECT * FROM mail_item;

-- решение принимали по количеству потерянных строк
SELECT COUNT(*) FROM mail_item_new;
SELECT COUNT(*) FROM mail_item;

DROP TABLE mail_item;
RENAME TABLE mail_item_new TO mail_item;
```

Для MyISAM-таблиц достаточно встроенного repair (`mysqlcheck -r` / `myisamchk`), для InnoDB это обычно не работает — там дамп+пересоздание или восстановление из бэкапа.

Дополнительно можно проверить таблицу штатными командами:

```bash
sudo su - zimbra -c "mysql -e 'CHECK TABLE mail_item; REPAIR TABLE mail_item;'" mboxgroup11 2>&1
```

### 0.6. Возвращаем MySQL в штатный режим (до лечения ящиков!)

Всё, что дальше (счётчики, папки, восстановление писем), делается уже на штатно работающем MySQL, обязательно после снятия дампа и чинки таблиц.

```bash
# убираем из конфига innodb_force_recovery
sudo su - zimbra -c "sed -i '/innodb_force_recovery/d' /opt/zimbra/conf/my.cnf"

# перезапуск честным образом
sudo su - zimbra -c "zmcontrol restart" 2>&1
sudo su - zimbra -c "zmcontrol status"

# убеждаемся, что MySQL работает штатно
sudo su - zimbra -c "mysqladmin ping"
```

**Важный нюанс порядка:** если править счётчики и папки в аварийном режиме `innodb_force_recovery` (особенно на высоких уровнях) — велик риск новых конфликтов и потери правок при перезапуске. Сначала поднимаем MySQL штатно, делаем контрольные запросы, и только потом лечим конкретные ящики.

### 0.7. Ящики, у которых «сломался» счётчик номеров

После починки базы нашлись ящики, которые перестали отправлять и принимать почту: письмо вроде уходит, но «застревает», новые не приходят.

Типичная причина — у ящика в таблице `mailbox` хранится `item_id_checkpoint` (номер следующего свободного id элемента). Во время лечения он мог оказаться меньше фактически занятых номеров. Zimbra начинает конфликтовать по id.

```bash
# смотрим счётчик и фактический max id по ящику
sudo su - zimbra -c "mysql --default-character-set=utf8 mboxgroup11 -t -e \
 \"SELECT mailbox_id, item_id_checkpoint FROM mailbox WHERE mailbox_id=11; \
   SELECT MAX(id) AS max_id FROM mail_item WHERE mailbox_id=11\""
```

Лечение — поднять контрольную точку выше актуального максимума (с запасом):

```bash
sudo su - zimbra -c "mysql mboxgroup11 -e \"
UPDATE mailbox SET item_id_checkpoint = 300000 WHERE mailbox_id=11;
SELECT mailbox_id, item_id_checkpoint FROM mailbox WHERE mailbox_id=11;\""
```

> Иногда аналогичная проверка нужна не только в `mboxgroup*`, но и в общесистемной таблице `mailbox` базы `zimbra` (id проверять по конкретному ящику).

Если симптом остался — перейти к проверке папок (п. 0.8): приём письма идёт через системные папки, и без них ящик тоже «молчит».

### 0.8. Ящики без системных папок

Другая находка — ящики, у которых в `mail_item` не оказалось строк `type=1` (папки: Inbox, Sent, Drafts, Trash...). Без них ящик не принимает и не отображает почту.

Диагностика:

```bash
# сколько вообще элементов по типам в ящике
sudo su - zimbra -c "mysql mboxgroup11 -t -e \
 \"SELECT type, COUNT(*) FROM mail_item WHERE mailbox_id=11 GROUP BY type\""
# если строк type=1 нет — папки отсутствуют
```

Лечение — создать системные папки. Папки должны иметь строго определённые id (1..17) и корректные родительские связи, поэтому их не «выдумывают», а берут шаблон у здорового ящика из соседней базы и переносят, назначая новые `uuid` и нужный `mailbox_id`.

```bash
# шаблон строк папок берем, например, у здорового ящика 129 из mboxgroup29
sudo su - zimbra -c "mysql mboxgroup29 -N -e \\
 \"SELECT id,name,parent_id,folder_id,flags,metadata FROM mail_item \\
   WHERE mailbox_id=129 AND type=1\""
```

Пример вставки недостающих папок (значения `metadata/date/uuid` подставить из шаблона/актуальные):

```sql
INSERT INTO mail_item (mailbox_id,id,type,parent_id,folder_id,date,size,
  unread,flags,subject,name,metadata,mod_metadata,mod_content,change_date,uuid)
VALUES
  (11,1,1,NULL,NULL,<date>,0,0,0,NULL,'USER_ROOT','<metadata>',1,1,<date>,'<new_uuid>'),
  (11,2,1,1,2,<date>,0,0,0,NULL,'Inbox','<metadata>',1,1,<date>,'<new_uuid>'),
  -- ...
;
```

В нашем случае недостающие id (набор `1,2,3,4,5,6,7,8,9,10,11,13,14,15,16,17`) вычислялись как разность стандартного набора и уже существующих папок ящика. После восстановления папок проверяем, что ящик снова принимает письма и видит папки в веб-клиенте.

### 0.9. Что это дало и где всплыла тема статьи

Сервер ожил: MySQL стартует, почта принимается и отправляется. Но во время лечения выяснилось: восстановленная база «младше» реального состояния `store`.

Таблица `mail_item` в `mboxgroup*` содержала не все записи о письмах — часть строк отсутствовала либо была повреждена и потеряна при пересоздании. Сами письма как blob-файлы в каталоге `store` остались на месте и целы.

Дальше — как найти эти «осиротевшие» письма и вернуть им записи в базе.

---

## Симптомы и постановка задачи

После сбоя в некоторых ящиках письма «исчезли»: их нет ни в веб-клиенте, ни в IMAP, ни в поиске. При этом в каталоге `store` файлы на месте.

**Диагноз:** повреждены/частично потеряны строки таблицы `mail_item` в одной из баз `mboxgroup*`, а сами blob-файлы не тронуты.

**Задача:** вернуть письма в базу без потери содержимого и без создания дублей.

## Как Zimbra хранит почту

Каждое письмо — это физический файл в `store` и строка в таблице `mail_item` в БД `mboxgroup*`.

Структура файла:

```text
store/0/<mailbox_id>/msg/<dir>/<item_id>-<mod>.msg
dir = item_id // 4096
```

Пример: файл `262540-696006.msg` лежит в каталоге `64`.

Важные поля `mail_item`:

| Поле | Назначение |
|---|---|
| `type` | `1` — папка, `4` — беседа (conversation), `5` — письмо |
| `folder_id`, `index_id`, `imap_id` | Связи/идентификаторы |
| `date`, `size` | Дата и размер |
| `blob_digest` | Контрольная сумма (SHA-256, base64) содержимого файла |
| `mod_content`, `mod_metadata` | Счётчики изменений; `mod_content` должен совпадать с числом в имени файла |
| `metadata` | bencode-словарь с метаданными письма |

## Диагностика: где письмо есть, а в базе нет

Все запросы выполняем от пользователя `zimbra` (либо через `sudo su - zimbra`).

Сначала смотрим, что есть в базе у ящика:

```bash
sudo su - zimbra -c "mysql mboxgroup11 -N -e \"SELECT id,type,folder_id FROM mail_item WHERE mailbox_id=11\""
```

Затем составляем инвентаризацию `store`: список файлов `<id>-<mod>.msg`. Письмо считаем потерянным, если файл есть, а подходящей строки `type=5` с этим `id` (или с тем же содержимым по хэшу) в базе нет.

## Собираем список «потерянных» писем

Скрипт сканирует `store` и выгружает кандидатов в TSV (`id`, `mod`, `from`, `to`, `subject`, `date`, `size`, `sha16`, каталог, путь).

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
import os, hashlib, re, email.header, email.utils

MID = sys.argv[1]
# ... идем по /opt/zimbra/store/0/<MID>/msg, ловим .msg, снимаем заголовки
```

**Тонкость окружения:** сервер на Ubuntu 16.04 / Zimbra 8, системный Python 3.5.2. При выводе не-ASCII обязательно указывать `PYTHONIOENCODING=utf-8`, иначе будет падение на кириллице:

```bash
PYTHONIOENCODING=utf-8 /usr/bin/python3 report_missing.py 11 > restore_11.tsv
```

## Дедупликация: не плодим дубли

Среди кандидатов много повторов — одно письмо пришло дважды (разные часовые пояса, пересылки, повторные доставки).

Ключ дубликата — кортеж:

- нормализованный `From` (без пробелов, кавычек, `<>`, в нижнем регистре);
- нормализованный `To` (аналогично);
- тема в нижнем регистре, схлопнутые пробелы;
- дата в абсолютном времени (`email.utils.parsedate_tz` + `mktime_tz`).

Пример: «14:27 +0200» и «15:27 +0300» — одно и то же письмо. В реале из ~19500 кандидатов дублей оказалось ~7900.

```python
def norm_addr(s):
    return re.sub(r'[\\s<>"\']+', '', (s or '').lower())

def epoch(date_str):
    t = email.utils.parsedate_tz(date_str)
    return email.utils.mktime_tz(t) if t else None

key = (norm_addr(frm), norm_addr(to), re.sub(r'\s+', ' ', subj).lower(), epoch(date))
```

## Фильтрация по смыслу/правилам

Перед восстановлением полезно отфильтровать мусор и ненужные письма:

- исключить письма с темой, начинающейся на `[SPAM]`;
- убрать служебные ящики (например, `billing@example.ru`);
- проверять совпадение не только по `To`, но и по `Cc`.

Важно читать `To/Cc` из самих `.msg`-файлов, а не из сводного отчёта:

- заголовки `Cc/To` могут быть folded, приходить на несколько строк; перед разбором нужно делать unfold;
- письмо может быть адресовано пользователю только в `Received: ... for <user@example.ru>` (типичный случай Bcc) — такие письма тоже нужно учитывать;
- темы могут быть в RFC2047 (`base64`/`quoted-printable`, UTF-8) — декодировать через `decode_header` / `make_header`.

```python
# разворачивание folded-заголовков
txt = re.sub(r'\n[ \t]+', ' ', txt)

# контроль, что письмо реально для user@example.ru
if 'user@example.ru' in ' '.join([hdr_from, hdr_to, hdr_cc]).lower() \
   or re.search(r'for <user@example\.ru>', hdr_received):
    keep(c)
```

## Генерируем SQL для вставки `mail_item`

Берём отобранные `.msg` и формируем `INSERT`: берём `From/To/Subject/Date`, считаем SHA-256, собираем bencode-metadata и определяем папку (`Inbox/2` или `Sent/5`, если отправитель — сам ящик).

```sql
INSERT INTO mail_item
 (mailbox_id,id,type,parent_id,folder_id,index_id,imap_id,date,size,
  locator,blob_digest,unread,flags,tags,sender,recipients,subject,
  metadata,mod_metadata,mod_content,change_date,uuid)
VALUES (11,262540,5,NULL,2,262540,262540,<ts>,<size>,
  1,'<digest>',0,0,0,'<sender>','<recip>','<subject>',
  '<meta>',1,1,<ts>,NULL);
```

> **Кодировка — критична.** Загрузку выполнять так:

```bash
mysql --default-character-set=utf8 mboxgroup11 < /tmp/restore_11.sql
```

Файл SQL должен быть сохранён в UTF-8 (при генерации использовать `encoding="utf-8"`).

## Симптом «Missing Blob for item N»

После вставки часть писем в UI не открывается. Причина обычно не в отсутствии файла, а в несовпадении метаданных.

### Причина 1: `mod_content`

Если вставили строку с `mod_content=1`, а файл называется `<id>-<реальный_mod>.msg`, Zimbra ищет файл по `mod_content` и не находит его.

Лечение — выставить реальное число из имени файла:

```sql
UPDATE mail_item SET mod_content=696006 WHERE mailbox_id=11 AND id=262540;
```

### Причина 2: `blob_digest`

Если digest посчитан с ошибкой нормализации (например, base64 содержит `/`, а в SQL его случайно заменили) или не совпадает с реальным SHA-256 файла, Zimbra считает blob некорректным и показывает `Missing Blob`.

Лечение — пересчитать digest по файлу и обновить:

```python
import hashlib, base64

d = base64.b64encode(hashlib.sha256(open(path, 'rb').read()).digest()).decode()
```

```sql
UPDATE mail_item SET blob_digest='...' WHERE mailbox_id=11 AND id=<id>;
```

**Правило проверки:** base64 от SHA-256 — это всегда стандартная base64-кодировка. Проверяйте совпадение с значением, вычисленным по реальному файлу, а не «на глаз».

## Пересборка поискового индекса (`zmprov rim`)

После правок БД нужно пересобрать индекс ящика. Перед этим иногда полезно удалить старый индекс:

```bash
sudo su - zimbra -c "rm -rf /opt/zimbra/index/0/11"
sudo su - zimbra -c "zmprov rim user@example.ru start"
sudo su - zimbra -c "zmprov rim user@example.ru status"
# ждать, пока статус станет idle
```

На большом ящике (сотни тысяч писем) `rim` занимает заметное время. Проверяйте статус до `idle`.

## Проверка результата

```sql
mysql --default-character-set=utf8mb4 mboxgroup11 -t -e \
  "SELECT COUNT(*) FROM mail_item WHERE mailbox_id=11 AND type=5 AND id>=<start_id>"

mysql --default-character-set=utf8mb4 mboxgroup11 -t -e \
  "SELECT id,folder_id,sender,subject,mod_content FROM mail_item WHERE mailbox_id=11 AND id=262540"
```

Признаки успеха:

- строки в БД на месте;
- `sender/subject` читаемые (нет кракозябр);
- `mod_content` совпадает с числом в имени файла;
- `blob_digest` совпадает с SHA-256 файла;
- письмо открывается в веб-клиенте;
- поиск находит письмо после `rim`.

## Памятка (боевые грабли)

- Не выполнять восстановление под обычным пользователем: `zimbra` использует сокет `/opt/zimbra/data/tmp/mysql/mysql.sock`.
- `PYTHONIOENCODING=utf-8` обязателен для Python 3.5 на Ubuntu 16.04 при выводе не-ASCII.
- Загрузка SQL: `mysql --default-character-set=utf8`; сам файл SQL — в UTF-8.
- Раскладка `store`: `store/0/<mbox_id>/msg/(item_id//4096)/<item_id>-<mod>.msg`.
- Не читать только заголовки — делайте unfold для folded-строк `Cc/To` и проверяйте `Received: for <addr>` (Bcc).
- Ключ дедупликации — абсолютное время, а не строка даты с часовым поясом.
- `mod_content` в `mail_item` должен совпадать с числом в имени файла.
- `blob_digest` — стандартный base64(SHA-256 файла), без текстовых «правок».

## Итог

Письма вернулись в ящики, поиск заработал, дубли не созданы, кириллица цела. Ключ к успеху — аккуратный ключ дедупликации (`From, To, Subject, UTC-время`), проверка кодировок на всех этапах и сверка двух полей `mail_item` с реальным blob-файлом: `mod_content` и `blob_digest`.
