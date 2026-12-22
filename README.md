
# DB Backup (dbbackdump) for Cotonti

[![Version](https://img.shields.io/badge/version-3.0.1-blue.svg)](https://github.com/webitproff/dbbackdump-cotonti)
[![Cotonti Compatibility](https://img.shields.io/badge/Cotonti-Verona%201.0-orange.svg)](https://github.com/Cotonti/Cotonti)
[![PHP](https://img.shields.io/badge/PHP-8.5-purple.svg)](https://www.php.net/releases/8_5_6.php)
[![License](https://img.shields.io/badge/license-BSD--3--Clause-lightgrey.svg)](https://github.com/webitproff/dbbackdump-cotonti/blob/master/License.txt)

A modern database backup and restore plugin for Cotonti CMS. Runs in a single process, supports two engines (native `mysqldump` and pure PHP), handles large databases correctly, shows real-time progress, and does not bring down the site during dumps of tens of gigabytes.

---

## 📑 Table of Contents

- [1. General Information](#1-general-information)
  - [1.1. What is dbbackdump](#11-what-is-dbbackdump)
  - [1.2. Key Features](#12-key-features)
  - [1.3. System Requirements](#13-system-requirements)
  - [1.4. Compatibility](#14-compatibility)
  - [1.5. License](#15-license)
- [2. How It Works](#2-how-it-works)
  - [2.1. Overall Architecture](#21-overall-architecture)
  - [2.2. Plugin Structure](#22-plugin-structure)
  - [2.3. Two Backup Engines](#23-two-backup-engines)
  - [2.4. Backup File Format](#24-backup-file-format)
  - [2.5. Backup Creation Process](#25-backup-creation-process)
  - [2.6. Restore Process](#26-restore-process)
  - [2.7. State System (.job.json)](#27-state-system-jobjson)
  - [2.8. AJAX API](#28-ajax-api)
  - [2.9. Logging](#29-logging)
  - [2.10. Backup Rotation](#210-backup-rotation)
- [3. Usage Rules](#3-usage-rules)
  - [3.1. Access Rights](#31-access-rights)
  - [3.2. Limitations](#32-limitations)
  - [3.3. Operational Recommendations](#33-operational-recommendations)
  - [3.4. What You Must Never Do](#34-what-you-must-never-do)
- [4. Step-by-Step Installation Guide](#4-step-by-step-installation-guide)
  - [4.1. Method 1: via Cotonti Admin Panel](#41-method-1-via-cotonti-admin-panel)
  - [4.2. Method 2: manually via FTP/SFTP](#42-method-2-manually-via-ftpsftp)
  - [4.3. Setting Permissions](#43-setting-permissions)
  - [4.4. Configuring the Plugin](#44-configuring-the-plugin)
  - [4.5. Verifying Operation](#45-verifying-operation)
- [5. Step-by-Step Security Guide](#5-step-by-step-security-guide)
  - [5.1. Step 1: Choosing Backup Storage Location](#51-step-1-choosing-backup-storage-location)
  - [5.2. Step 2: Protecting the Backup Directory](#52-step-2-protecting-the-backup-directory)
  - [5.3. Step 3: File Permissions](#53-step-3-file-permissions)
  - [5.4. Step 4: Protecting the AJAX Endpoint](#54-step-4-protecting-the-ajax-endpoint)
  - [5.5. Step 5: XK Tokens and CSRF](#55-step-5-xk-tokens-and-csrf)
  - [5.6. Step 6: Separate MySQL User](#56-step-6-separate-mysql-user)
  - [5.7. Step 7: mysqldump Security](#57-step-7-mysqldump-security)
  - [5.8. Step 8: HTTPS and Headers](#58-step-8-https-and-headers)
  - [5.9. Step 9: Regular Audit](#59-step-9-regular-audit)
  - [5.10. Step 10: Backing Up Your Backups](#510-step-10-backing-up-your-backups)
- [6. Step-by-Step Usage Guide](#6-step-by-step-usage-guide)
  - [6.1. Creating a Backup](#61-creating-a-backup)
  - [6.2. Downloading a Backup](#62-downloading-a-backup)
  - [6.3. Restoring from a Backup](#63-restoring-from-a-backup)
  - [6.4. Deleting a Backup](#64-deleting-a-backup)
  - [6.5. Cancelling an Operation](#65-cancelling-an-operation)
- [7. Possible Problems and Solutions](#7-possible-problems-and-solutions)
  - [7.1. Plugin Does Not Create Backup Directory](#71-plugin-does-not-create-backup-directory)
  - [7.2. mysqldump Not Found](#72-mysqldump-not-found)
  - [7.3. Timeout and Connection Drop](#73-timeout-and-connection-drop)
  - [7.4. Large Databases](#74-large-databases)
  - [7.5. Error 500 During Dump](#75-error-500-during-dump)
  - [7.6. Tables Not Restored](#76-tables-not-restored)
  - [7.7. Memory Limit Exceeded](#77-memory-limit-exceeded)
  - [7.8. Garbled Characters Instead of Cyrillic](#78-garbled-characters-instead-of-cyrillic)
  - [7.9. Interrupted Dump Still Hanging](#79-interrupted-dump-still-hanging)
  - [7.10. Progress Bar Not Moving](#710-progress-bar-not-moving)
- [8. Logs and Diagnostics](#8-logs-and-diagnostics)
- [9. FAQ — Frequently Asked Questions](#9-faq--frequently-asked-questions)
- [10. Plugin Update](#10-plugin-update)
- [11. Plugin Removal](#11-plugin-removal)
- [12. Roadmap](#12-roadmap)
- [13. Changelog](#13-changelog)
- [14. Contributing](#14-contributing)
- [15. License](#15-license)
- [16. Contacts and Support](#16-contacts-and-support)

---

## 1. General Information

### 1.1. What is dbbackdump

**dbbackdump** is a plugin for [Cotonti](https://github.com/Cotonti/Cotonti/) CMS that allows a site administrator to create, download, restore, and delete MySQL database backups directly from the admin panel, without needing to access the server via SSH, use phpMyAdmin, or third-party tools.

The plugin was developed as a "modern replacement" for outdated database backup solutions that:

- load the entire database into memory → fail on large databases;
- do not show progress → admin doesn't know if the operation is working;
- do not allow cancelling the operation → you have to wait for a timeout;
- do not support streaming restore → consume all memory during restore;
- cannot work with `mysqldump` → slow and incomplete.

**dbbackdump** solves all these problems.

### 1.2. Key Features

- **Two dump engines:**
  - *native* — uses system `mysqldump` via `proc_open()` and immediately compresses the stream to gzip;
  - *pure-PHP* — if `mysqldump` is unavailable, dumps tables using a cursor by PRIMARY KEY in batches of 1000 rows;
- **Streaming restore** — gzip is read in 512 KB chunks, SQL queries are parsed on the fly without loading the entire dump into memory;
- **Real-time progress** — via AJAX polling of the `.job.json` state;
- **Operation cancellation** — the "Cancel" button interrupts dump/restore mid-way;
- **Backup rotation** — automatic deletion of old copies based on the `keep_backups` setting;
- **File protection** — `.htaccess` + `index.php` are created automatically in the backup folder;
- **Security** — Cotonti authorization + XK token verification on every AJAX request;
- **Logging** — all errors are written to `.log` inside the backup folder with a truncated SQL tail.

### 1.3. System Requirements

| Component | Minimum Version | Recommended |
|-----------|-----------------|-------------|
| PHP       | 8.5             | 8.5+        |
| MySQL     | 8.0             | 8.4+        |
| MariaDB   | 10.6            | 11.4+       |
| Cotonti   | Verona 1.0.0    | Verona 1.0.0+ |
| PHP Extensions | pdo_mysql, zlib | + proc_open, exec |

**Required PHP extensions:**
- `pdo_mysql` — required, otherwise Cotonti won't work;
- `zlib` — required, without it there will be no gzip compression;
- `mbstring` — for truncating long SQL errors in the log;
- `json` — built into PHP ≥ 8.0.

**Optional extensions / functions:**
- `proc_open` — needed for native `mysqldump` mode;
- `exec` — needed for checking `mysqldump` version;
- `ignore_user_abort` — needed to continue working after closing the tab.

If `proc_open`/`exec` are disabled by the hosting, the plugin automatically switches to the pure-PHP engine.

**Important:** the plugin uses the `Pdo\Mysql` class (new PHP 8.5 API). It will not work on PHP 8.4 and below.


___  
> 
> 
> ### [Hosting that just works](https://beget.com/p1479352/hosting/virtual)  
>   
> **Dependable hosting for all your websites. Simple, hassle-free, and built to keep things running smoothly.**  
> Get priority support with my projects when you sign up using my referral link.  
>   
>  <a href="https://beget.com/p1479352/hosting/virtual" rel="nofollow"><img width="57" height="57" alt="apple-touch-icon-57x57-precomposed" src="https://github.com/user-attachments/assets/24feef57-0fb1-4707-86e2-355c79af6e30" /></a>   
>   
>   
> ### [Хостинг, который просто работает](https://beget.com/p1479352/hosting/virtual)  
> **Готов для гарантированной работы любых ваших сайтов без танцев с бубном!**   
>   Зарегистрируйтесь по моей ссылке и получите приоритетную поддержку при работе с моими разработками, и не только с ними.
>   
___ 



### 1.4. Compatibility

The plugin has been tested on:

- **Cotonti Verona** 1.0.0+;
- **MySQL** 8.0, 8.4;
- **MariaDB** 10.6 — 11.4;
- **PHP** 8.5;
- **Apache** 2.4, **Nginx** (with php-fpm), **LiteSpeed**.

### 1.5. License

BSD 3-Clause. Full text is in the `License.txt` file.

---

## 2. How It Works

### 2.1. Overall Architecture

The plugin consists of four main parts:

1. **Admin page** (`dbbackdump.admin.php` + template) — UI, buttons, backup table.
2. **AJAX endpoint** (`dbbackdump.ajax.php`) — handler for all asynchronous requests.
3. **Function library** (`inc/dbbackdump.functions.php`) — all logic.
4. **State file** (`.job.json` in the backup folder) — the "bridge" between the long-running process and AJAX polling.

Key idea: **everything runs in a single PHP process**. The plugin does not use cron, queues, forks, or background workers. Dump/restore is started directly inside the AJAX request `start_dump`/`start_restore`, and progress is written to the `.job.json` file, which is simultaneously read by other AJAX requests `status`.

This provides:

- **ease of installation** — no need to configure cron or daemons;
- **portability** — works on any shared hosting with PHP;
- **transparency** — easy to debug, all actions are visible in the log.

### 2.2. Plugin Structure

```
plugins/dbbackdump/
├── dbbackdump.setup.php        # plugin registration and configuration
├── dbbackdump.admin.php        # admin page controller
├── dbbackdump.ajax.php         # AJAX endpoint
├── inc/
│   └── dbbackdump.functions.php  # plugin core
├── lang/
│   ├── dbbackdump.ru.lang.php    # Russian localization
│   └── dbbackdump.en.lang.php    # English localization
├── tpl/
│   └── dbbackdump.admin.tpl      # admin page template
└── README.md                     # this file
```

### 2.3. Two Backup Engines

#### 2.3.1. Native — `mysqldump`

Used if:
- the `prefer_mysqldump` option is enabled;
- a valid binary is specified in `mysqldump_path`;
- the `exec()` function is allowed on the hosting.

Algorithm:
1. `mysqldump` is launched via `proc_open()` with flags `--single-transaction --quick --routines --triggers --hex-blob --default-character-set=utf8mb4`.
2. The password is passed via the `MYSQL_PWD` environment variable — this prevents the password from appearing in `ps aux`.
3. The process stdout is read in 128 KB chunks.
4. Each chunk is immediately written to the gzip file.
5. stderr is read separately after the process completes, and an exception is thrown on non-zero exit code.

**Pros:** speed, support for routines, triggers, events, correct escaping.

**Cons:** requires `exec` and `proc_open`; requires `mysqldump` on the server; client version must be ≥ server version.

#### 2.3.2. Pure-PHP — cursor by PRIMARY KEY

Used if `mysqldump` is unavailable.

Algorithm:
1. Get the list of tables via `SHOW TABLES`.
2. For each table:
   - write `DROP TABLE IF EXISTS`;
   - write the result of `SHOW CREATE TABLE`;
   - determine the PRIMARY KEY (`SHOW KEYS FROM ... WHERE Key_name='PRIMARY'`);
   - read rows in batches of 1000 sorted by PK;
   - for the next batch use `WHERE pk > last_value` — this protects against "window shifting" during concurrent writes;
   - write `INSERT INTO ... VALUES (...), (...), ...;`
3. If a table has no PRIMARY KEY — read everything in one `SELECT`, but this is dangerous on large tables.

**Pros:** works anywhere PHP is available; no `mysqldump` needed.

**Cons:** slower; does not preserve triggers, events, routines; worse for tables without PRIMARY KEY; may be slow for full-text tables with heavy data.

### 2.4. Backup File Format

The file is a standard gzip-compressed SQL dump compatible with:

- `mysql < backup.sql`;
- `gunzip < backup.sql.gz | mysql dbname`;
- phpMyAdmin (import);
- Adminer;
- any other SQL client.

Dump header:

```sql
-- Cotonti DB Backup (pure-PHP cursor)
-- 2026-10-16T12:34:56+00:00
-- DB: my_database

SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS=0;
SET SQL_MODE='NO_AUTO_VALUE_ON_ZERO';
SET time_zone='+00:00';
```

Then tables follow, and at the end:

```sql
SET FOREIGN_KEY_CHECKS=1;
```

Filename: `backup_YYYY-MM-DD_HH-II-SS.sql.gz`.

### 2.5. Backup Creation Process

1. Admin clicks the "Create Backup" button.
2. JS sends an AJAX request `a=start_dump` with the XK token.
3. `dbbackdump_start_dump()`:
   - checks if another process is already running (reads `.job.json`);
   - sets `ignore_user_abort(true)`, `set_time_limit(0)`, `memory_limit=1024M`;
   - generates the filename and opens gzip;
   - writes the initial state to `.job.json` (`status=running`);
   - selects the engine (mysqldump or pure-PHP);
   - performs the dump;
   - upon completion calls `dbbackdump_rotate()` — deletes old copies;
   - writes the `done` state to `.job.json`.
4. In parallel, JS polls `a=status` every 1200 ms and updates the progress bar.
5. Upon completion, JS reloads the page.

### 2.6. Restore Process

Restore is the most complex part because it needs to:

- not load the entire `.sql.gz` into memory;
- correctly parse SQL taking into account quotes, escaping, multi-line strings, and `;` inside `INSERT`;
- show progress as the file is read;
- be able to interrupt when "Cancel" is pressed.

Algorithm of `dbbackdump_run_restore()`:

1. Sets `FOREIGN_KEY_CHECKS=0`, `NAMES utf8mb4`, `SQL_MODE`.
2. Opens `.sql.gz` via `fopen('compress.zlib://...')`.
3. Reads in 512 KB chunks into a buffer.
4. Scans the buffer character by character, tracking:
   - `$inStr` — inside a single quote;
   - `$inBt` — inside a backtick (table/column name);
   - `$escape` — after `\`;
   - `''` — as an escaped quote inside a string.
5. As soon as a `;` is encountered outside a string and outside a backtick — all text before it is considered a query and executed via `Cot::$db->query($sql)`.
6. The executed prefix is removed from the buffer (`substr($buffer, $i+1)`), and position `$i` is reset to 0.
7. **Important:** `$i` is not reset when reading a new chunk — only after a query is successfully executed. Otherwise, quotes in the already-scanned part of the buffer are re-counted, `$inStr` gets stuck, `;` stops being recognized, and INSERTs are silently skipped.
8. Every 50 executed queries:
   - `.job.json` is updated (progress via `ftell($fh) / filesize($path)`);
   - checks if the admin pressed "Cancel".
9. Upon completion — `FOREIGN_KEY_CHECKS=1`.

### 2.7. State System (.job.json)

The `.job.json` file in the backup folder is the "bridge" between the long-running process and AJAX polling. Structure:

```json
{
  "status":  "running",
  "type":    "dump",
  "file":    "backup_2026-10-16_12-34-56.sql.gz",
  "percent": 42,
  "message": "Table x92374_pages (12/35)",
  "started": 1760618096,
  "finished": null,
  "error":   null
}
```

Possible `status` values:

| Status | Meaning |
|--------|---------|
| `running` | Operation is currently in progress |
| `done` | Successfully completed |
| `error` | Error, the `error` field contains the text |
| `cancelled` | Cancelled by user |
| *(absent)* | File doesn't exist → plugin considers nothing is running |

### 2.8. AJAX API

All requests go to `index.php?r=dbbackdump&a=<action>&x=<XK>`.

| Action | Method | Parameters | Returns |
|--------|--------|------------|---------|
| `start_dump` | GET | — | `{status, percent, message}` |
| `start_restore` | GET | `name=<file>` | `{status, percent, message}` |
| `status` | GET | — | `{status, percent, message, file, error}` |
| `cancel` | GET | — | `{ok: true}` |
| `download` | GET | `name=<file>` | binary gzip |

All responses (except `download`) are JSON:

```json
{ "ok": true, "data": { ... } }
```

or

```json
{ "ok": false, "error": "error text" }
```

### 2.9. Logging

The `.log` file in the backup folder. Format:

```
2026-10-16T12:34:56+00:00 DUMP OK backup_2026-10-16_12-34-56.sql.gz
2026-10-16T12:35:10+00:00 RESTORE OK backup_2026-10-16_12-34-56.sql.gz
2026-10-16T12:36:22+00:00 SQL error: SQLSTATE[42S02]: Base table or view not found | SQL head: DROP TABLE IF EXISTS `foo`
```

**Rule:** if something goes wrong during restore — first look at `.log`.

### 2.10. Backup Rotation

After each successful dump, `dbbackdump_rotate()` is called. It reads the `keep_backups` config (default 14) and deletes all copies starting from the 15th (sorted by modification date, newest at top).

If `keep_backups = 0` — rotation is disabled, copies accumulate.

---

## 3. Usage Rules

### 3.1. Access Rights

Only **Cotonti administrators** with the `plug.dbbackdump.A` permission have access to the plugin. This is checked in:

- `dbbackdump.admin.php` — for the settings page;
- `dbbackdump.ajax.php` — for all AJAX actions.

A non-administrator will receive HTTP 403.

### 3.2. Limitations

- **One process at a time.** You cannot run two dumps in parallel — the second request will return the current status of the first.
- **Only MySQL / MariaDB.** PostgreSQL, SQLite, etc. are not supported.
- **Only `.sql.gz` in the backup folder.** Files with other extensions are not visible in the list and are not deleted.
- **Only built-in gzip.** Formats `.zip`, `.bz2`, `.xz` are not supported.
- **No automatic scheduling.** The plugin does not do backups via cron — this is a deliberate decision to avoid forgotten tasks. If needed — set up an external cron and call the AJAX or CLI script.

### 3.3. Operational Recommendations

- Keep `keep_backups` within reasonable limits. 14 copies is optimal for most sites.
- Store an **external** copy: once a week download a fresh backup and store it on a separate medium / in the cloud / on another server.
- Before updating Cotonti, installing new plugins, or making major changes — **always** make a backup.
- Restore the database only during minimal load (at night), especially if you have many visitors.
- Periodically check `.log` — there may be "silent" SQL errors.
- Do not disable the built-in `.htaccess` and do not delete `index.php` from the backup folder.

### 3.4. What You Must Never Do

- ❌ **Delete `.htaccess` and `index.php`** from the backup folder.
- ❌ **Place the backup folder inside `public_html`** without protection (`deny from all`).
- ❌ **Set `backup_dir` with `777` permissions** — only `755` (or `750`, `770` depending on configuration).
- ❌ **Run restore on a live site** — first enable maintenance mode.
- ❌ **Use MySQL root** for the plugin — use a separate user with rights only to the required database.
- ❌ **Interrupt a dump** via `killall php-fpm` or server reboot — you may get a corrupted `.sql.gz` (though the plugin will delete it on restart, it's better not to let it happen).
- ❌ **Store backups only on the same disk** as the database — if the disk dies, both data and backups die.

---

## 4. Step-by-Step Installation Guide

### 4.1. Method 1: via Cotonti Admin Panel

1. **Download** the plugin archive from GitHub: `dbbackdump-cotonti-x.y.z.zip`.
2. Log in to the Cotonti **admin panel** as administrator.
3. Go to **Extensions → Manage Plugins** (`/admin.php?m=extensions`).
4. Click **"Install new plugin"** or **"Upload plugin"**.
5. Select the downloaded `.zip` and confirm installation.
6. The plugin will appear in the list. If it is not activated automatically — click **"Install"**.
7. Go to **Tools → DB Backup** (`/admin.php?m=other&p=dbbackdump`).

### 4.2. Method 2: manually via FTP/SFTP

1. Download the plugin from GitHub.
2. Unpack the archive locally.
3. Upload the `dbbackdump/` folder to `/plugins/` of your Cotonti site.
4. Ensure the structure is as follows:
   ```
   /plugins/dbbackdump/dbbackdump.setup.php
   /plugins/dbbackdump/dbbackdump.admin.php
   /plugins/dbbackdump/dbbackdump.ajax.php
   /plugins/dbbackdump/inc/dbbackdump.functions.php
   /plugins/dbbackdump/lang/dbbackdump.ru.lang.php
   /plugins/dbbackdump/lang/dbbackdump.en.lang.php
   /plugins/dbbackdump/tpl/dbbackdump.admin.tpl
   ```
5. Log in to the Cotonti admin panel.
6. Go to **Extensions → Manage Plugins**.
7. Find `dbbackdump` in the list and click **"Install"**.
8. Ensure the plugin is active.
9. Go to **Tools → DB Backup**.

### 4.3. Setting Permissions

The plugin creates the backup folder automatically. By default, this is `datas/dbbackdump` relative to the site root. Permissions:

```bash
# via SSH
chmod 755 /path/to/site/datas/dbbackdump
chown www-data:www-data /path/to/site/datas/dbbackdump   # web server user
```

If hosting without SSH — use the **file manager** in the control panel and set permissions to `755`.

If the folder **is not created automatically** — create it manually and set `755`.

### 4.4. Configuring the Plugin

Go to **Extensions → Manage Plugins → dbbackdump → Settings**. There are 4 parameters:

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| `backup_dir` | `datas/dbbackdump` | Backup folder (relative to site root or absolute path) |
| `keep_backups` | `14` | How many latest copies to keep (0 = unlimited) |
| `prefer_mysqldump` | `1` | Use `mysqldump` if available |
| `mysqldump_path` | `/usr/bin/mysqldump` | Absolute path to `mysqldump` |

**Example of a secure configuration:**

```
backup_dir     = /var/backups/cotonti/dbbackdump   (outside public_html!)
keep_backups   = 14
prefer_mysqldump = 1
mysqldump_path = /usr/bin/mysqldump
```

If the folder is outside `public_html` — download via browser will not work, but the dump/restore itself will. In that case, download via SSH/rsync.

### 4.5. Verifying Operation

1. Open **Tools → DB Backup**.
2. Ensure the header displays:
   - **Engine**: `mysqldump (native)` — if mysqldump is available;
   - **Engine**: `pure-PHP (cursor)` — if not.
3. Click **"Create Backup"**.
4. Wait for completion — the progress bar should reach 100%.
5. Check the `datas/dbbackdump/` folder — there should be a `backup_*.sql.gz` file and a `.log` file.
6. Download the backup and open it with an archiver — there should be readable SQL inside.
7. Delete the test backup (or keep it as the first working one).

Done. The plugin is installed and working.

---

## 5. Step-by-Step Security Guide

Backup security is a critical part. The dump contains **the entire** database: logins, passwords (as hashes), emails, private messages, IP addresses. A dump leak = full site compromise.

Below are 10 steps to take after installation.

### 5.1. Step 1: Choosing Backup Storage Location

**Bad option:**

```
/var/www/site/public_html/datas/dbbackdump/
```

If the server ever serves the file via a direct link (and it will if `.htaccess` fails), anyone who knows the URL can download the dump.

**Good option:**

```
/var/backups/cotonti/dbbackdump/
```

or any directory **outside** the site root. In the plugin settings, specify the absolute path:

```
backup_dir = /var/backups/cotonti/dbbackdump
```

Note: `data/`, `datas/`, `storage/` and similar directories are often **already** outside `public_html` — that's good. Check this on your hosting.

### 5.2. Step 2: Protecting the Backup Directory

If the folder is still inside `public_html` — the plugin will automatically create two files:

- **`.htaccess`** (for Apache):
  ```apache
  Require all denied
  Deny from all
  Options -Indexes
  ```
- **`index.php`** — a stub for directories without `index`:
  ```php
  <?php http_response_code(403);
  ```

**Check** both files after the first plugin run. If they are missing — create them manually.

**For Nginx:** `.htaccess` **does not work**. Add to the server config:

```nginx
location ^~ /datas/dbbackdump/ {
    deny all;
    return 403;
}
```

**For LiteSpeed** `.htaccess` works, but check that `AllowOverride All` is enabled for your vhost.

### 5.3. Step 3: File Permissions

```bash
chmod 755 /var/backups/cotonti/dbbackdump
chmod 640 /var/backups/cotonti/dbbackdump/*.sql.gz
chmod 640 /var/backups/cotonti/dbbackdump/.log
chmod 640 /var/backups/cotonti/dbbackdump/.job.json
```

Never set `777` — this opens the folder for writing by any system user.

### 5.4. Step 4: Protecting the AJAX Endpoint

The AJAX endpoint (`index.php?r=dbbackdump`) is already protected by:

- authorization check (`cot_auth('plug', 'dbbackdump', 'A')`);
- XK token check (`cot_check_xg()`).

**What can be strengthened:**

- Add HTTP Basic Auth to `/index.php?r=dbbackdump` via `.htaccess` (double protection).
- Restrict access by IP in `.htaccess`:
  ```apache
  <If "%{QUERY_STRING} =~ /r=dbbackdump/">
      Require ip 203.0.113.42
      Require ip 198.51.100.0/24
  </If>
  ```
- Log all requests to the AJAX endpoint.

### 5.5. Step 5: XK Tokens and CSRF

Cotonti uses XK tokens (similar to CSRF tokens) for all state-changing actions. The plugin verifies the token on **every** AJAX request via `cot_check_xg()`.

**What this provides:** even if an attacker tricks the admin into opening a malicious page, the browser cannot execute the request without the correct XK.

**What can be improved:**

- Ensure `Cot::$sys['xk']` does **not** leak into the JS console / third-party scripts.
- Never disable `cot_check_xg()` under any circumstances.
- If you use a CDN or third-party widgets — check that they do not read the `data-xk` attribute.

### 5.6. Step 6: Separate MySQL User

Do not use MySQL root for the site. Create a separate user:

```sql
CREATE USER 'cotonti_backup'@'localhost' IDENTIFIED BY 'strong_password_here';
GRANT SELECT, LOCK TABLES, SHOW VIEW, EVENT, TRIGGER ON `your_db`.* TO 'cotonti_backup'@'localhost';
-- For restore, also need:
GRANT INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, INDEX, REFERENCES ON `your_db`.* TO 'cotonti_backup'@'localhost';
FLUSH PRIVILEGES;
```

Set this user in the Cotonti config (`datas/config.php` → `$cfg['mysqluser']`, `$cfg['mysqlpassword']`).

**Advantage:** if the password leaks through a dump/log, the attacker does not get root access.

### 5.7. Step 7: mysqldump Security

The plugin passes the MySQL password via the `MYSQL_PWD` environment variable, not via the command line. This means the **password is not visible in `ps aux`**.

Check that on the server:

- `mysqldump` does not have the suid bit (`ls -l $(which mysqldump)` — there should be no `s` in permissions);
- `proc_open` and `exec` are not in `disable_functions` (if they are — pure-PHP is used);
- `mysqldump` version ≥ MySQL server version (otherwise compatibility issues may occur).

### 5.8. Step 8: HTTPS and Headers

The plugin works over the same protocol as the admin panel. **Always** use HTTPS:

- without HTTPS the XK token and dump contents can be intercepted;
- admin cookies are transmitted in plain text (if the `Secure` flag is not set).

Ensure that:

- the server has a valid TLS certificate (Let's Encrypt);
- HTTP redirects to HTTPS;
- session cookies have the `Secure`, `HttpOnly`, `SameSite=Lax` (or `Strict`) flags.

### 5.9. Step 9: Regular Audit

Once a month:

1. Check `.log` for errors and suspicious entries.
2. Check the backup list — for any extra files.
3. Check `.htaccess` — has it been modified.
4. Check folder permissions — are they not `777`.
5. Check that rotation works (old files are deleted).
6. Perform a test restore on a **separate** copy of the site (staging).

### 5.10. Step 10: Backing Up Your Backups

**Golden rule:** 3-2-1.

- **3** copies of data;
- **2** different media;
- **1** copy off-site (off the server).

Minimum: once a week download a fresh backup and store it:

- on a local computer;
- in the cloud (Yandex.Disk, Google Drive, Dropbox, S3);
- on a backup server.

Automation via cron:

```bash
# Every day at 04:00 fetch all fresh dumps
0 4 * * * rsync -avz --remove-source-files user@site:/var/backups/cotonti/dbbackdump/ /home/backup/cotonti/
```

---

## 6. Step-by-Step Usage Guide

### 6.1. Creating a Backup

1. Open **Tools → DB Backup**.
2. Ensure no process is running (progress bar is hidden).
3. Click **"Create Backup"**.
4. A progress bar and a **"Cancel"** button will appear.
5. Wait for completion — status becomes `done`, progress 100%, page reloads.
6. The new backup appears at the top of the table.

**How long does it take?** Depends on database size and chosen engine:

| Database Size | mysqldump | pure-PHP |
|---------------|-----------|----------|
| 10 MB         | 1-2 sec   | 3-5 sec  |
| 100 MB        | 5-15 sec  | 30-60 sec |
| 1 GB          | 1-2 min   | 5-15 min |
| 10 GB         | 10-20 min | 1-3 hours |

### 6.2. Downloading a Backup

1. Find the required file in the table.
2. Click **"Download"** — the file will start downloading.
3. The file is served as `application/gzip` with the `Content-Disposition: attachment` header.

**Attention:** download goes through the AJAX endpoint, i.e., via PHP. This means:

- if you have `max_execution_time = 30` and the file takes longer to download — the process may be killed;
- for large files (>1 GB) it's better to use SFTP/rsync.

### 6.3. Restoring from a Backup

⚠️ **Restore completely overwrites the current database.** All data created after the backup will be lost.

1. **Enable maintenance mode.** In Cotonti this is done via the admin panel (Settings → General → Maintenance Mode) or manually.
2. Ensure you have a **current** backup (just made) — in case the restore goes wrong.
3. Open **Tools → DB Backup**.
4. Find the required backup in the table.
5. Click **"Restore"**.
6. Confirm the action in the dialog.
7. Wait for progress to complete — status becomes `done`.
8. **Check `.log`** for SQL errors.
9. Visit the site, check key pages.
10. Disable maintenance mode.

**If restore fails midway:** some tables are already overwritten, some are not. The only guaranteed fix is to run the restore again from the same backup. Do not try to "finish by hand" — you will almost always get inconsistent data.

### 6.4. Deleting a Backup

1. Find the file in the table.
2. Click **"Delete"**.
3. Confirm the action.
4. The page reloads, the file disappears from the list.

**Attention:** deletion is irreversible. The file is physically erased from disk.

### 6.5. Cancelling an Operation

1. If an operation is running — the **"Cancel"** button is available.
2. Click it.
3. The plugin sets the `cancelled` status in `.job.json`.
4. The dump/restore process will see this on the next check (every 50 queries during restore, once per table during dump) and will interrupt.
5. The backup file (during dump) will be deleted.

**Attention:** cancellation is not instantaneous. During restore it may take a few seconds until the current batch of queries completes. During dump on large tables — likewise.

---

## 7. Possible Problems and Solutions

### 7.1. Plugin Does Not Create Backup Directory

**Symptom:** error "Cannot create /path/to/datas/dbbackdump".

**Causes and solutions:**

1. **No permissions on the parent directory.**
   ```bash
   chmod 755 /path/to/datas
   ```
   Or set `backup_dir` to an existing directory where you have write permissions.

2. **Directory is outside `open_basedir` paths.**
   Check `phpinfo()` → `open_basedir`. If the path is not included — set `backup_dir` within the allowed zone.

3. **Disk is full.**
   ```bash
   df -h
   ```
   Free up space or move the folder.

4. **SELinux / AppArmor blocks writing.**
   ```bash
   sudo restorecon -Rv /var/backups/cotonti/
   ```
   Or configure the policy.

### 7.2. mysqldump Not Found

**Symptom:** header displays `pure-PHP (cursor)` even though `prefer_mysqldump = 1`.

**Causes and solutions:**

1. **Incorrect path to `mysqldump`.**
   ```bash
   which mysqldump
   # /usr/bin/mysqldump
   ```
   Set this path in the settings.

2. **`exec()` in `disable_functions`.**
   Check `phpinfo()` → `disable_functions`. If `exec` or `proc_open` is there — use pure-PHP (just disable `prefer_mysqldump`).

3. **`mysqldump` is not installed.**
   ```bash
   sudo apt install mysql-client       # Debian/Ubuntu
   sudo yum install mysql              # CentOS/RHEL
   ```

4. **No execution permissions.**
   ```bash
   ls -l $(which mysqldump)   # should be -rwxr-xr-x
   ```

### 7.3. Timeout and Connection Drop

**Symptom:** process starts but after 30-60 seconds fails with 504 Gateway Timeout or 500.

**Causes and solutions:**

1. **`max_execution_time`.**
   The plugin calls `set_time_limit(0)`, but on some hostings this is prohibited. Check:
   ```bash
   php -i | grep max_execution_time
   ```
   If it's `30` and cannot be overridden — contact hosting support.

2. **Nginx `fastcgi_read_timeout`.**
   ```nginx
   fastcgi_read_timeout 3600s;
   fastcgi_send_timeout 3600s;
   ```
   Reload nginx: `sudo systemctl reload nginx`.

3. **Apache `TimeOut`.**
   ```apache
   TimeOut 3600
   ```
   Or via `.htaccess`:
   ```apache
   <IfModule mod_reqtimeout.c>
       RequestReadTimeout header=0 body=0
   </IfModule>
   ```

4. **Cloudflare / CDN.**
   Cloudflare by default cuts requests >100 seconds. Enable **"Bypass Cache"** for URL `index.php?r=dbbackdump*` or disable proxying for the admin panel.

5. **Load balancer.**
   If the site is behind an LB — increase `idle timeout` to 1 hour.

### 7.4. Large Databases

**Symptom:** dump of a large database (>5 GB) fails, gzip file is corrupted.

**Solutions:**

1. **Use mysqldump.** Pure-PHP for 10+ GB is hours of work. With mysqldump — minutes.
2. **Split tables.** If there are giant tables (logs, cache) — exclude them from the dump or dump them separately.
3. **Increase `memory_limit`.**
   ```ini
   memory_limit = 2048M
   ```
4. **Check `tmpdir`.** When working with large tables, MySQL may write temporary files. Ensure there is enough space:
   ```bash
   df -h /tmp
   ```

### 7.5. Error 500 During Dump

**Symptom:** AJAX request fails with HTTP 500, nothing is written to `.log`.

**Causes and solutions:**

1. **Fatal PHP error.** Check the PHP `error_log`:
   ```bash
   tail -f /var/log/php/error.log
   ```
   Or in the hosting panel.

2. **Exceeded `memory_limit`.** Increase to 512-1024 MB.

3. **`proc_open` not allowed.** Disable `prefer_mysqldump`.

4. **SQL parsing error in pure-PHP.** Check that PHP version ≥ 8.5.

### 7.6. Tables Not Restored

**Symptom:** progress reaches 100%, but data does not appear. In `.log` — nothing.

**Cause:** this was a classic problem with `$i` reset in older plugin versions. If your version < 3.0.1 — update.

**Check:** the log should contain `RESTORE OK`. If not — the process failed silently, look for the cause in the PHP `error_log`.

**If version ≥ 3.0.1 and still not working:**

1. Check that the SQL dump is valid. Unpack gzip and look at it:
   ```bash
   gunzip -c backup_*.sql.gz | head -100
   ```
2. Check that the dump contains the required tables:
   ```bash
   gunzip -c backup_*.sql.gz | grep -c "^INSERT INTO"
   ```
3. Check `.log` for specific SQL errors. If there is `SQL error` — the plugin "swallowed" the problematic query. Find it by `SQL head:` and figure it out manually.

### 7.7. Memory Limit Exceeded

**Symptom:** `Allowed memory size of XXX bytes exhausted`.

**Solutions:**

1. Increase `memory_limit` to 1024 MB.
2. The plugin already sets `ini_set('memory_limit', '1024M')`, but if the hosting blocks `ini_set` — it won't help. Then use pure-PHP (not mysqldump) or split the database.

### 7.8. Garbled Characters Instead of Cyrillic

**Symptom:** after restore, instead of Russian letters — `????` or `ÐŸÑ€Ð¸Ð²ÐµÑ‚`.

**Causes and solutions:**

1. **Dump in a different encoding.** Check the dump header:
   ```bash
   gunzip -c backup_*.sql.gz | head -5
   ```
   Should be `SET NAMES utf8mb4;`.

2. **Database not in `utf8mb4`.** Check:
   ```sql
   SHOW CREATE DATABASE my_db;
   ```
   If the encoding is not `utf8mb4` — the plugin is not to blame, the problem is in the source database.

3. **Connection not in `utf8mb4`.** Check `datas/config.php` → `$cfg['mysqlcharset']`.

### 7.9. Interrupted Dump Still Hanging

**Symptom:** `.job.json` contains `status=running`, but no process is running. The "Create Backup" button is disabled.

**Solution:** delete `.job.json` manually:

```bash
rm /path/to/backups/.job.json
```

**Attention:** before deleting, ensure the process is **definitely** not running (`ps aux | grep php`). Otherwise you will remove the "bridge" between the process and the UI, but the process will continue working.

### 7.10. Progress Bar Not Moving

**Symptom:** progress bar is stuck at 0% or N%, not moving.

**Causes and solutions:**

1. **`setInterval` in JS stopped.** Check the browser console for errors.
2. **AJAX request `status` returns 403 or 500.** Check Network in DevTools.
3. **XK token expired.** Reload the page.
4. **`.job.json` file is not being written.** Check permissions on the backup folder (755) and on the file itself (640).
5. **Long table.** On large tables progress may stand still for minutes. Just wait.

---

## 8. Logs and Diagnostics

### 8.1. Where to Look

| What | Where |
|------|-------|
| Plugin log | `datas/dbbackdump/.log` |
| Current state | `datas/dbbackdump/.job.json` |
| PHP errors | `/var/log/php/error.log`, site `error_log` |
| MySQL errors | `/var/log/mysql/error.log` |
| Apache errors | `/var/log/apache2/error.log` |
| Nginx errors | `/var/log/nginx/error.log` |

### 8.2. What to Check First

1. **`.job.json`** — what status.
2. **`.log`** — is there `SQL error`, `DUMP FAIL`, `RESTORE FAIL`.
3. **DevTools → Network** — what AJAX requests are going, what they return.
4. **DevTools → Console** — are there JS errors.
5. **PHP `error_log`** — are there fatal errors.

### 8.3. Enabling Verbose Logging

Cotonti can log SQL queries in development mode. In `datas/config.php`:

```php
$cfg['debug_mode'] = true;
$cfg['devmode'] = true;
```

After that, all plugin queries (including restore) will be visible in the Cotonti debug panel with execution time and stack trace.

**Attention:** do not leave these flags enabled on production.

---

## 9. FAQ — Frequently Asked Questions

### General

**Q: Does the plugin make backups on a schedule?**

A: No. Scheduling is a cron task, not a plugin task. Set up an external cron that calls the AJAX endpoint `start_dump` with a valid XK.

**Q: Can the plugin back up files (images, attachments)?**

A: No. Only the database. For files use `tar`/`rsync`.

**Q: Does the plugin work with PostgreSQL?**

A: No. Only MySQL and MariaDB.

**Q: Does the plugin work on Cotonti Verona?**

A: Yes, starting from version 3.0.0. The plugin is designed for Cotonti Verona 1.0.x (PHP 8.5).

**Q: What to do if the hosting disables `proc_open`?**

A: The plugin will automatically switch to the pure-PHP engine. Just make sure `prefer_mysqldump` does not interfere.

**Q: Can I restore a single table?**

A: Not natively. But you can unpack the `.sql.gz` and extract the required `INSERT INTO`, then execute it manually via phpMyAdmin.

### Security

**Q: Are dumps accessible from the browser via a direct link?**

A: No, if `.htaccess` or Nginx config is correct. Check manually.

**Q: What if `.htaccess` doesn't work (Nginx)?**

A: Add `location ^~ /path/to/backups/ { deny all; }` to the Nginx config.

**Q: Does the MySQL password get into logs?**

A: No, the plugin passes the password via `MYSQL_PWD`, not via command-line arguments.

**Q: Is HTTPS required?**

A: Absolutely. Without HTTPS the XK token and dump contents can be intercepted.

**Q: Can I give access to the plugin to non-admins?**

A: No. Only admins with the `plug.dbbackdump.A` permission.

### Usage

**Q: How long does creating a backup take?**

A: Depends on database size and engine. See the table in section 6.1.

**Q: Can I run two dumps simultaneously?**

A: No. The second request will return the status of the first.

**Q: What to do if the dump fails midway?**

A: Check `.log` and PHP `error_log`. Usually it's `memory_limit`, `max_execution_time`, or an SQL error.

**Q: What to do if restore fails midway?**

A: Run it again. Do not try to "finish by hand".

**Q: How to cancel an operation?**

A: The "Cancel" button in the UI. Cancellation is not instantaneous.

**Q: Where are backups stored?**

A: In the folder specified in `backup_dir`. Default is `datas/dbbackdump`.

**Q: How to change the backup folder?**

A: In the plugin settings.

**Q: How to change the number of stored copies?**

A: The `keep_backups` parameter.

**Q: How to disable rotation?**

A: Set `keep_backups = 0`.

### Problems

**Q: Plugin does not see old backups.**

A: Check the file extension — only `.sql.gz`. Check read permissions.

**Q: Progress bar is not moving.**

A: Check Network in DevTools. Possibly the XK token expired — reload the page.

**Q: Error "Call to undefined method CotDB::exec()".**

A: This was a bug in old plugin versions. Update to 3.0.1+. In new versions `CotDB::query()` is used everywhere.

**Q: Restore completed but data did not appear.**

A: Check `.log` for `SQL error`. Most likely one of the queries failed. Find it by `SQL head:` and figure it out manually.

**Q: Garbled characters after restore.**

A: Check database and connection encoding (`utf8mb4`).

**Q: Large table takes long to restore.**

A: Normal. Pure-PHP restore of 10+ GB can take hours. Use mysqldump for dump and `mysql < backup.sql` via SSH for restore.

---

## 10. Plugin Update

1. **Make a database backup** using the standard method.
2. Download the new version from GitHub.
3. In the Cotonti admin panel → Extensions → dbbackdump → **"Update"**.
4. If updating via the admin panel is not available — unpack over the old folder, preserving `datas/dbbackdump/` with backups.
5. Check the plugin settings — new parameters are sometimes added.
6. Make a test dump to verify.

---

## 11. Plugin Removal

1. Make a final database backup.
2. Download all necessary backups from the `datas/dbbackdump/` folder — **they are not deleted when the plugin is removed**, but it's better to be safe.
3. In the Cotonti admin panel → Extensions → dbbackdump → **"Delete"**.
4. Delete the `/plugins/dbbackdump/` folder manually if it remains.
5. Delete the `datas/dbbackdump/` folder manually if not needed.

---

## 12. Roadmap

- [ ] CLI mode for running from cron without HTTP.
- [ ] Storing backups in S3-compatible storage.
- [ ] On-the-fly dump encryption (age, gpg).
- [ ] PostgreSQL support.
- [ ] Selective restore of individual tables.
- [ ] Differential dumps.
- [ ] Web interface for viewing `.log`.
- [ ] Email notifications after dump completion.

---

## 13. Changelog

### v3.0.1 (2026-10-16)

- Fixed a bug with the SQL parser in `dbbackdump_run_restore()`: resetting `$i` inside the `fread` loop caused silent skipping of INSERTs.
- Improved SQL error logging — now `SQL head` is written (first 300 characters of the problematic query).
- Admin panel layout migrated to Bootstrap 5.3.
- All hardcoded Russian strings moved to `.lang.php`.
- Fixed outdated requirements: PHP 8.5, Cotonti Verona 1.0.x.

### v3.0.0 (2026-10-01)

- Completely rewritten from scratch.
- Two engines: mysqldump and pure-PHP cursor.
- Streaming restore without loading into memory.
- Real-time progress via AJAX.
- Operation cancellation.
- Automatic backup folder protection.

---

## 14. Contributing

Pull requests are welcome. Before submitting:

1. Fork the repository.
2. Create a branch `feature/your-feature` or `fix/your-bug`.
3. Follow PSR-12.
4. Add tests if possible.
5. Update `README.md` and `CHANGELOG`.
6. Submit a PR with a description: what, why, how to test.

---

## 15. License

BSD 3-Clause. See `License.txt`.

---

## 16. Contacts and Support

- **GitHub Issues:** [github.com/webitproff/dbbackdump-cotonti/issues](https://github.com/webitproff/dbbackdump-cotonti/issues)
- **Cotonti Forum:** [abuyfile.com/ru/forums/cotonti/custom/plugs](https://abuyfile.com/ru/forums/cotonti/custom/plugs)
- **Author:** webitproff


___

# РУССКИЙ

# DB Backup (dbbackdump) для Cotonti

[![Version](https://img.shields.io/badge/version-3.0.1-blue.svg)](https://github.com/webitproff/dbbackdump-cotonti)
[![Cotonti Compatibility](https://img.shields.io/badge/Cotonti-Verona%201.0-orange.svg)](https://github.com/Cotonti/Cotonti)
[![PHP](https://img.shields.io/badge/PHP-8.5-purple.svg)](https://www.php.net/releases/8_5_6.php)
[![License](https://img.shields.io/badge/license-BSD--3--Clause-lightgrey.svg)](https://github.com/webitproff/dbbackdump-cotonti/blob/master/License.txt)

Современный плагин резервного копирования и восстановления базы данных для CMS Cotonti. Работает в один процесс, поддерживает два движка (нативный `mysqldump` и чистый PHP), умеет корректно обрабатывать большие базы данных, показывает прогресс в реальном времени и не роняет сайт при дампах объёмом десятки гигабайт.

---

## 📑 Оглавление

- [1. Общие сведения](#1-общие-сведения)
  - [1.1. Что такое dbbackdump](#11-что-такое-dbbackdump)
  - [1.2. Ключевые возможности](#12-ключевые-возможности)
  - [1.3. Системные требования](#13-системные-требования)
  - [1.4. Совместимость](#14-совместимость)
  - [1.5. Лицензия](#15-лицензия)
- [2. Принципы работы](#2-принципы-работы)
  - [2.1. Общая архитектура](#21-общая-архитектура)
  - [2.2. Структура плагина](#22-структура-плагина)
  - [2.3. Два движка резервного копирования](#23-два-движка-резервного-копирования)
  - [2.4. Формат файла бэкапа](#24-формат-файла-бэкапа)
  - [2.5. Процесс создания бэкапа](#25-процесс-создания-бэкапа)
  - [2.6. Процесс восстановления](#26-процесс-восстановления)
  - [2.7. Система состояний (.job.json)](#27-система-состояний-jobjson)
  - [2.8. AJAX API](#28-ajax-api)
  - [2.9. Логирование](#29-логирование)
  - [2.10. Ротация бэкапов](#210-ротация-бэкапов)
- [3. Правила использования](#3-правила-использования)
  - [3.1. Права доступа](#31-права-доступа)
  - [3.2. Ограничения](#32-ограничения)
  - [3.3. Рекомендации по эксплуатации](#33-рекомендации-по-эксплуатации)
  - [3.4. Что категорически нельзя делать](#34-что-категорически-нельзя-делать)
- [4. Пошаговое руководство по установке](#4-пошаговое-руководство-по-установке)
  - [4.1. Способ 1: через админку Cotonti](#41-способ-1-через-админку-cotonti)
  - [4.2. Способ 2: вручную через FTP/SFTP](#42-способ-2-вручную-через-ftpsftp)
  - [4.3. Настройка прав доступа](#43-настройка-прав-доступа)
  - [4.4. Конфигурирование плагина](#44-конфигурирование-плагина)
  - [4.5. Проверка работоспособности](#45-проверка-работоспособности)
- [5. Пошаговое руководство по безопасности](#5-пошаговое-руководство-по-безопасности)
  - [5.1. Шаг 1: выбор места для хранения бэкапов](#51-шаг-1-выбор-места-для-хранения-бэкапов)
  - [5.2. Шаг 2: защита директории бэкапов](#52-шаг-2-защита-директории-бэкапов)
  - [5.3. Шаг 3: права на файлы](#53-шаг-3-права-на-файлы)
  - [5.4. Шаг 4: защита AJAX-эндпоинта](#54-шаг-4-защита-ajax-эндпоинта)
  - [5.5. Шаг 5: XK-токены и CSRF](#55-шаг-5-xk-токены-и-csrf)
  - [5.6. Шаг 6: отдельный пользователь MySQL](#56-шаг-6-отдельный-пользователь-mysql)
  - [5.7. Шаг 7: безопасность mysqldump](#57-шаг-7-безопасность-mysqldump)
  - [5.8. Шаг 8: HTTPS и заголовки](#58-шаг-8-https-и-заголовки)
  - [5.9. Шаг 9: регулярный аудит](#59-шаг-9-регулярный-аудит)
  - [5.10. Шаг 10: резервное копирование резервных копий](#510-шаг-10-резервное-копирование-резервных-копий)
- [6. Пошаговое руководство по использованию](#6-пошаговое-руководство-по-использованию)
  - [6.1. Создание резервной копии](#61-создание-резервной-копии)
  - [6.2. Скачивание бэкапа](#62-скачивание-бэкапа)
  - [6.3. Восстановление из бэкапа](#63-восстановление-из-бэкапа)
  - [6.4. Удаление бэкапа](#64-удаление-бэкапа)
  - [6.5. Отмена операции](#65-отмена-операции)
- [7. Возможные проблемы и их решения](#7-возможные-проблемы-и-их-решения)
  - [7.1. Плагин не создаёт директорию для бэкапов](#71-плагин-не-создаёт-директорию-для-бэкапов)
  - [7.2. mysqldump не найден](#72-mysqldump-не-найден)
  - [7.3. Таймаут и обрыв соединения](#73-таймаут-и-обрыв-соединения)
  - [7.4. Большие базы данных](#74-большие-базы-данных)
  - [7.5. Ошибка 500 при дампе](#75-ошибка-500-при-дампе)
  - [7.6. Не восстанавливаются таблицы](#76-не-восстанавливаются-таблицы)
  - [7.7. Memory limit exceeded](#77-memory-limit-exceeded)
  - [7.8. Кракозябры вместо кириллицы](#78-кракозябры-вместо-кириллицы)
  - [7.9. Прерванный дамп остался висеть](#79-прерванный-дамп-остался-висеть)
  - [7.10. Прогресс-бар не двигается](#710-прогресс-бар-не-двигается)
- [8. Логи и диагностика](#8-логи-и-диагностика)
- [9. FAQ — часто задаваемые вопросы](#9-faq--часто-задаваемые-вопросы)
- [10. Обновление плагина](#10-обновление-плагина)
- [11. Удаление плагина](#11-удаление-плагина)
- [12. Дорожная карта](#12-дорожная-карта)
- [13. История изменений](#13-история-изменений)
- [14. Участие в разработке](#14-участие-в-разработке)
- [15. Лицензия](#15-лицензия)
- [16. Контакты и поддержка](#16-контакты-и-поддержка)

---

## 1. Общие сведения

### 1.1. Что такое dbbackdump

**dbbackdump** — это плагин для CMS [Cotonti](https://github.com/Cotonti/Cotonti/), который предоставляет администратору сайта возможность создавать, скачивать, восстанавливать и удалять резервные копии базы данных MySQL прямо из административной панели, без необходимости заходить на сервер по SSH, использовать phpMyAdmin или сторонние утилиты.

Плагин разработан как «современная замена» устаревших решений для бэкапа БД, которые:

- грузят всю базу в память → падают на больших БД;
- не показывают прогресс → админ не понимает, работает ли операция;
- не дают отменить операцию → приходится ждать таймаута;
- не поддерживают потоковое восстановление → съедают всю память при restore;
- не умеют работать с `mysqldump` → медленно и неполно.

**dbbackdump** решает все эти проблемы.

### 1.2. Ключевые возможности

- **Два движка дампа:**
  - *native* — использует системный `mysqldump` через `proc_open()` и сразу сжимает поток в gzip;
  - *pure-PHP* — если `mysqldump` недоступен, дампит таблицы курсором по PRIMARY KEY батчами по 1000 строк;
- **Потоковое восстановление** — gzip читается порциями по 512 КБ, SQL-запросы разбираются «на лету» без загрузки всего дампа в память;
- **Прогресс в реальном времени** — через AJAX опрос состояния `.job.json`;
- **Отмена операции** — кнопка «Отменить» прерывает dump/restore на середине;
- **Ротация бэкапов** — автоматическое удаление старых копий по настройке `keep_backups`;
- **Защита файлов** — `.htaccess` + `index.php` создаются автоматически в папке бэкапов;
- **Безопасность** — авторизация Cotonti + проверка XK-токена на каждом AJAX-запросе;
- **Логирование** — все ошибки пишутся в `.log` внутри папки бэкапов с усечённым SQL-хвостом.

### 1.3. Системные требования

| Компонент | Минимальная версия | Рекомендуемая |
|-----------|--------------------|---------------|
| PHP       | 8.5                | 8.5+          |
| MySQL     | 8.0                | 8.4+          |
| MariaDB   | 10.6               | 11.4+         |
| Cotonti   | Verona 1.0.0       | Verona 1.0.0+ |
| Расширения PHP | pdo_mysql, zlib | + proc_open, exec |

**Обязательные расширения PHP:**
- `pdo_mysql` — обязательно, иначе Cotonti не работает;
- `zlib` — обязательно, без него не будет gzip-сжатия;
- `mbstring` — для обрезки длинных SQL-ошибок в логе;
- `json` — встроен в PHP ≥ 8.0.

**Опциональные расширения / функции:**
- `proc_open` — нужен для native-режима `mysqldump`;
- `exec` — нужен для проверки версии `mysqldump`;
- `ignore_user_abort` — нужен для продолжения работы после закрытия вкладки.

Если `proc_open`/`exec` запрещены хостингом, плагин автоматически переключается на pure-PHP движок.

**Важно:** плагин использует класс `Pdo\Mysql` (новый API PHP 8.5). На PHP 8.4 и ниже работать не будет.

### 1.4. Совместимость

Плагин протестирован на:

- **Cotonti Verona** 1.0.0+;
- **MySQL** 8.0, 8.4;
- **MariaDB** 10.6 — 11.4;
- **PHP** 8.5;
- **Apache** 2.4, **Nginx** (с php-fpm), **LiteSpeed**.

### 1.5. Лицензия

BSD 3-Clause. Полный текст — в файле `License.txt`.

---

## 2. Принципы работы

### 2.1. Общая архитектура

Плагин состоит из четырёх основных частей:

1. **Админ-страница** (`dbbackdump.admin.php` + шаблон) — UI, кнопки, таблица бэкапов.
2. **AJAX-эндпоинт** (`dbbackdump.ajax.php`) — обработчик всех асинхронных запросов.
3. **Библиотека функций** (`inc/dbbackdump.functions.php`) — вся логика.
4. **Файл состояния** (`.job.json` в папке бэкапов) — «мост» между длительным процессом и AJAX-опросом.

Ключевая идея: **всё работает в одном PHP-процессе**. Плагин не использует cron, очереди, форки или фоновые воркеры. Запуск дампа/восстановления происходит прямо внутри AJAX-запроса `start_dump`/`start_restore`, а прогресс пишется в файл `.job.json`, который параллельно читается другими AJAX-запросами `status`.

Это даёт:

- **простоту установки** — не нужно настраивать cron или демоны;
- **переносимость** — работает на любом шаред-хостинге с PHP;
- **прозрачность** — легко отлаживать, все действия видны в логе.

### 2.2. Структура плагина

```
plugins/dbbackdump/
├── dbbackdump.setup.php        # регистрация плагина и его конфигурации
├── dbbackdump.admin.php        # контроллер админ-страницы
├── dbbackdump.ajax.php         # AJAX-эндпоинт
├── inc/
│   └── dbbackdump.functions.php  # ядро плагина
├── lang/
│   ├── dbbackdump.ru.lang.php    # русская локализация
│   └── dbbackdump.en.lang.php    # английская локализация
├── tpl/
│   └── dbbackdump.admin.tpl      # шаблон админ-страницы
└── README.md                     # этот файл
```

### 2.3. Два движка резервного копирования

#### 2.3.1. Native — `mysqldump`

Используется если:
- включена опция `prefer_mysqldump`;
- в `mysqldump_path` указан существующий бинарь;
- функция `exec()` разрешена на хостинге.

Алгоритм:
1. Запускается `mysqldump` через `proc_open()` с флагами `--single-transaction --quick --routines --triggers --hex-blob --default-character-set=utf8mb4`.
2. Пароль передаётся через переменную окружения `MYSQL_PWD` — это исключает попадание пароля в `ps aux`.
3. stdout процесса читается порциями по 128 КБ.
4. Каждая порция немедленно пишется в gzip-файл.
5. stderr читается отдельно, после завершения процесса, и при ненулевом exit-code выбрасывается исключение.

**Плюсы:** скорость, поддержка routines, triggers, events, корректное экранирование.

**Минусы:** нужен `exec` и `proc_open`; нужен `mysqldump` на сервере; версия клиента должна быть ≥ версии сервера.

#### 2.3.2. Pure-PHP — cursor по PRIMARY KEY

Используется если `mysqldump` недоступен.

Алгоритм:
1. Получаем список таблиц через `SHOW TABLES`.
2. Для каждой таблицы:
   - пишем `DROP TABLE IF EXISTS`;
   - пишем результат `SHOW CREATE TABLE`;
   - определяем PRIMARY KEY (`SHOW KEYS FROM ... WHERE Key_name='PRIMARY'`);
   - читаем строки батчами по 1000 с сортировкой по PK;
   - для следующего батча используем `WHERE pk > last_value` — это защищает от «сдвига окна» при параллельной записи;
   - пишем `INSERT INTO ... VALUES (...), (...), ...;`
3. Если у таблицы нет PRIMARY KEY — читаем всё за один `SELECT`, но это опасно на больших таблицах.

**Плюсы:** работает везде, где есть PHP; не нужен `mysqldump`.

**Минусы:** медленнее; не сохраняет triggers, events, routines; хуже для таблиц без PRIMARY KEY; для полнотекстовых таблиц с тяжёлыми данными может тормозить.

### 2.4. Формат файла бэкапа

Файл — это обычный gzip-сжатый SQL-дамп, совместимый с:

- `mysql < backup.sql`;
- `gunzip < backup.sql.gz | mysql dbname`;
- phpMyAdmin (импорт);
- Adminer;
- любым другим SQL-клиентом.

Заголовок дампа:

```sql
-- Cotonti DB Backup (pure-PHP cursor)
-- 2026-10-16T12:34:56+00:00
-- DB: my_database

SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS=0;
SET SQL_MODE='NO_AUTO_VALUE_ON_ZERO';
SET time_zone='+00:00';
```

Далее — таблицы, и в конце:

```sql
SET FOREIGN_KEY_CHECKS=1;
```

Имя файла: `backup_YYYY-MM-DD_HH-II-SS.sql.gz`.

### 2.5. Процесс создания бэкапа

1. Админ жмёт кнопку «Создать бэкап».
2. JS отправляет AJAX-запрос `a=start_dump` с XK-токеном.
3. `dbbackdump_start_dump()`:
   - проверяет, не идёт ли уже другой процесс (читает `.job.json`);
   - ставит `ignore_user_abort(true)`, `set_time_limit(0)`, `memory_limit=1024M`;
   - генерирует имя файла и открывает gzip;
   - пишет начальное состояние в `.job.json` (`status=running`);
   - выбирает движок (mysqldump или pure-PHP);
   - выполняет дамп;
   - по завершении вызывает `dbbackdump_rotate()` — удаляет старые копии;
   - пишет состояние `done` в `.job.json`.
4. Параллельно JS раз в 1200 мс дёргает `a=status` и обновляет прогресс-бар.
5. По завершении JS перезагружает страницу.

### 2.6. Процесс восстановления

Восстановление — самая сложная часть, потому что нужно:

- не загружать весь `.sql.gz` в память;
- корректно разбирать SQL с учётом кавычек, экранирования, многострочных строк и `;` внутри `INSERT`;
- показывать прогресс по мере чтения файла;
- уметь прерваться по нажатию «Отменить».

Алгоритм `dbbackdump_run_restore()`:

1. Устанавливает `FOREIGN_KEY_CHECKS=0`, `NAMES utf8mb4`, `SQL_MODE`.
2. Открывает `.sql.gz` через `fopen('compress.zlib://...')`.
3. Читает порциями по 512 КБ в буфер.
4. Сканирует буфер посимвольно, отслеживая:
   - `$inStr` — внутри одинарной кавычки;
   - `$inBt` — внутри бэктика (имя таблицы/колонки);
   - `$escape` — после `\`;
   - `''` — как экранированную кавычку внутри строки.
5. Как только встречается `;` вне строки и вне бэктика — весь текст до него считается запросом и выполняется через `Cot::$db->query($sql)`.
6. Выполненный префикс удаляется из буфера (`substr($buffer, $i+1)`), позиция `$i` сбрасывается в 0.
7. **Важный момент:** `$i` не сбрасывается при чтении нового чанка — только после успешного выполнения запроса. Иначе кавычки в уже пройденной части буфера пересчитываются второй раз, `$inStr` залипает, `;` перестаёт распознаваться и INSERT'ы молча пропускаются.
8. Каждые 50 выполненных запросов:
   - обновляется `.job.json` (прогресс по `ftell($fh) / filesize($path)`);
   - проверяется, не нажал ли админ «Отменить».
9. По завершении — `FOREIGN_KEY_CHECKS=1`.

### 2.7. Система состояний (.job.json)

Файл `.job.json` в папке бэкапов — это «мост» между длительным процессом и AJAX-опросом. Структура:

```json
{
  "status":  "running",
  "type":    "dump",
  "file":    "backup_2026-10-16_12-34-56.sql.gz",
  "percent": 42,
  "message": "Table x92374_pages (12/35)",
  "started": 1760618096,
  "finished": null,
  "error":   null
}
```

Возможные значения `status`:

| Статус | Что значит |
|--------|------------|
| `running` | Операция выполняется прямо сейчас |
| `done` | Успешно завершено |
| `error` | Ошибка, в поле `error` — текст |
| `cancelled` | Прервано пользователем |
| *(отсутствует)* | Файла нет → плагин считает, что ничего не идёт |

### 2.8. AJAX API

Все запросы идут на `index.php?r=dbbackdump&a=<action>&x=<XK>`.

| Action | Метод | Параметры | Возвращает |
|--------|-------|-----------|------------|
| `start_dump` | GET | — | `{status, percent, message}` |
| `start_restore` | GET | `name=<файл>` | `{status, percent, message}` |
| `status` | GET | — | `{status, percent, message, file, error}` |
| `cancel` | GET | — | `{ok: true}` |
| `download` | GET | `name=<файл>` | бинарный gzip |

Все ответы (кроме `download`) — JSON вида:

```json
{ "ok": true, "data": { ... } }
```

или

```json
{ "ok": false, "error": "текст ошибки" }
```

### 2.9. Логирование

Файл `.log` в папке бэкапов. Формат:

```
2026-10-16T12:34:56+00:00 DUMP OK backup_2026-10-16_12-34-56.sql.gz
2026-10-16T12:35:10+00:00 RESTORE OK backup_2026-10-16_12-34-56.sql.gz
2026-10-16T12:36:22+00:00 SQL error: SQLSTATE[42S02]: Base table or view not found | SQL head: DROP TABLE IF EXISTS `foo`
```

**Правило:** если что-то пошло не так при восстановлении — первым делом смотрите `.log`.

### 2.10. Ротация бэкапов

После каждого успешного дампа вызывается `dbbackdump_rotate()`. Она читает конфиг `keep_backups` (по умолчанию 14) и удаляет все копии, начиная с 15-й по счёту (сортировка — по дате изменения, новые вверху).

Если `keep_backups = 0` — ротация выключена, копии накапливаются.

---

## 3. Правила использования

### 3.1. Права доступа

Доступ к плагину имеют **только администраторы Cotonti** с правом `plug.dbbackdump.A`. Это проверяется в:

- `dbbackdump.admin.php` — для страницы настроек;
- `dbbackdump.ajax.php` — для всех AJAX-действий.

Не-администратор получит HTTP 403.

### 3.2. Ограничения

- **Один процесс одновременно.** Нельзя запустить два дампа параллельно — второй запрос вернёт текущий статус первого.
- **Только MySQL / MariaDB.** PostgreSQL, SQLite и др. не поддерживаются.
- **Только `.sql.gz` в папке бэкапов.** Файлы с другим расширением не видны в списке и не удаляются.
- **Только встроенный gzip.** Формат `.zip`, `.bz2`, `.xz` не поддерживается.
- **Нет автоматического расписания.** Плагин не делает бэкапы по cron — это осознанное решение, чтобы не плодить забытые задачи. Если нужно — настраивайте внешний cron и дёргайте AJAX или CLI-скрипт.

### 3.3. Рекомендации по эксплуатации

- Держите `keep_backups` в разумных пределах. 14 копий — оптимально для большинства сайтов.
- Храните **внешнюю** копию: раз в неделю скачивайте свежий бэкап и складывайте его на отдельный носитель / в облако / на другой сервер.
- Перед обновлением Cotonti, установкой новых плагинов или крупными изменениями — **всегда** делайте бэкап.
- Восстанавливайте БД только в момент минимальной нагрузки (ночью), особенно если у вас много посетителей.
- Периодически проверяйте `.log` — там могут быть «тихие» ошибки SQL.
- Не отключайте встроенный `.htaccess` и не удаляйте `index.php` из папки бэкапов.

### 3.4. Что категорически нельзя делать

- ❌ **Удалять `.htaccess` и `index.php`** из папки бэкапов.
- ❌ **Размещать папку бэкапов внутри `public_html`** без защиты (`deny from all`).
- ❌ **Указывать `backup_dir` с правами `777`** — только `755` (или `750`, `770` в зависимости от конфигурации).
- ❌ **Запускать восстановление поверх работающего сайта** — сначала включите режим обслуживания.
- ❌ **Использовать root MySQL** для плагина — используйте отдельного пользователя с правами только на нужную БД.
- ❌ **Прерывать дамп** через `killall php-fpm` или перезагрузку сервера — можно получить битый `.sql.gz` (правда, плагин удалит его при рестарте, но лучше не доводить).
- ❌ **Хранить бэкапы только на том же диске**, где и БД — умрёт диск, умрут и данные, и бэкапы.

---

## 4. Пошаговое руководство по установке

### 4.1. Способ 1: через админку Cotonti

1. **Скачайте** архив плагина с GitHub: `dbbackdump-cotonti-x.y.z.zip`.
2. Войдите в **админку** Cotonti под администратором.
3. Перейдите в **Расширения → Управление плагинами** (`/admin.php?m=extensions`).
4. Нажмите **«Установить новый плагин»** или **«Upload plugin»**.
5. Выберите скачанный `.zip` и подтвердите установку.
6. Плагин появится в списке. Если он не активирован автоматически — нажмите **«Установить»**.
7. Перейдите в **Инструменты → DB Backup** (`/admin.php?m=other&p=dbbackdump`).

### 4.2. Способ 2: вручную через FTP/SFTP

1. Скачайте плагин с GitHub.
2. Распакуйте архив локально.
3. Загрузите папку `dbbackdump/` в `/plugins/` вашего Cotonti-сайта.
4. Убедитесь, что структура такая:
   ```
   /plugins/dbbackdump/dbbackdump.setup.php
   /plugins/dbbackdump/dbbackdump.admin.php
   /plugins/dbbackdump/dbbackdump.ajax.php
   /plugins/dbbackdump/inc/dbbackdump.functions.php
   /plugins/dbbackdump/lang/dbbackdump.ru.lang.php
   /plugins/dbbackdump/lang/dbbackdump.en.lang.php
   /plugins/dbbackdump/tpl/dbbackdump.admin.tpl
   ```
5. Войдите в админку Cotonti.
6. Перейдите в **Расширения → Управление плагинами**.
7. Найдите `dbbackdump` в списке и нажмите **«Установить»**.
8. Убедитесь, что плагин активен.
9. Перейдите в **Инструменты → DB Backup**.

### 4.3. Настройка прав доступа

Плагин создаёт папку для бэкапов автоматически. По умолчанию это `datas/dbbackdump` относительно корня сайта. Права:

```bash
# через SSH
chmod 755 /path/to/site/datas/dbbackdump
chown www-data:www-data /path/to/site/datas/dbbackdump   # пользователь веб-сервера
```

Если хостинг без SSH — используйте **файловый менеджер** в панели управления и выставьте права `755`.

Если папка **не создаётся автоматически** — создайте её вручную и выставьте `755`.

### 4.4. Конфигурирование плагина

Перейдите в **Расширения → Управление плагинами → dbbackdump → Настройки**. Доступны 4 параметра:

| Параметр | Значение по умолчанию | Описание |
|----------|-----------------------|----------|
| `backup_dir` | `datas/dbbackdump` | Папка для бэкапов (относительно корня сайта или абсолютный путь) |
| `keep_backups` | `14` | Сколько последних копий оставлять (0 = без ограничения) |
| `prefer_mysqldump` | `1` | Использовать `mysqldump`, если доступен |
| `mysqldump_path` | `/usr/bin/mysqldump` | Абсолютный путь к `mysqldump` |

**Пример безопасной конфигурации:**

```
backup_dir     = /var/backups/cotonti/dbbackdump   (вне public_html!)
keep_backups   = 14
prefer_mysqldump = 1
mysqldump_path = /usr/bin/mysqldump
```

Если папка вне `public_html` — скачивание через браузер не будет работать, но сам дамп/restore будет. Тогда скачивание делайте через SSH/rsync.

### 4.5. Проверка работоспособности

1. Откройте **Инструменты → DB Backup**.
2. Убедитесь, что в шапке отображается:
   - **Движок**: `mysqldump (native)` — если mysqldump доступен;
   - **Движок**: `pure-PHP (cursor)` — если нет.
3. Нажмите **«Создать бэкап»**.
4. Дождитесь завершения — прогресс-бар должен дойти до 100%.
5. Проверьте папку `datas/dbbackdump/` — там должен быть файл `backup_*.sql.gz` и файл `.log`.
6. Скачайте бэкап и откройте его архиватором — внутри должен быть читаемый SQL.
7. Удалите тестовый бэкап (или оставьте как первый рабочий).

Готово. Плагин установлен и работает.

---

## 5. Пошаговое руководство по безопасности

Безопасность резервных копий — это критическая часть. Дамп содержит **всю** базу: логины, пароли (в виде хешей), email, личные сообщения, IP-адреса. Утечка дампа = полный компромисс сайта.

Ниже — 10 шагов, которые нужно пройти после установки.

### 5.1. Шаг 1: выбор места для хранения бэкапов

**Плохой вариант:**

```
/var/www/site/public_html/datas/dbbackdump/
```

Если сервер вдруг отдаст файл по прямой ссылке (а он отдаст, если не сработает `.htaccess`), дамп скачает любой, кто знает URL.

**Хороший вариант:**

```
/var/backups/cotonti/dbbackdump/
```

или любая директория **вне** корня сайта. В настройках плагина укажите абсолютный путь:

```
backup_dir = /var/backups/cotonti/dbbackdump
```

Внимание: `data/`, `datas/`, `storage/` и подобные директории часто **уже** находятся вне `public_html` — это уже хорошо. Проверьте это на своём хостинге.

### 5.2. Шаг 2: защита директории бэкапов

Если папка всё-таки внутри `public_html` — плагин автоматически создаст два файла:

- **`.htaccess`** (для Apache):
  ```apache
  Require all denied
  Deny from all
  Options -Indexes
  ```
- **`index.php`** — заглушка для директорий без `index`:
  ```php
  <?php http_response_code(403);
  ```

**Проверьте** оба файла после первого запуска плагина. Если их нет — создайте вручную.

**Для Nginx:** `.htaccess` **не работает**. Добавьте в конфиг сервера:

```nginx
location ^~ /datas/dbbackdump/ {
    deny all;
    return 403;
}
```

**Для LiteSpeed** `.htaccess` работает, но проверьте, что `AllowOverride All` включён для вашего vhost.

### 5.3. Шаг 3: права на файлы

```bash
chmod 755 /var/backups/cotonti/dbbackdump
chmod 640 /var/backups/cotonti/dbbackdump/*.sql.gz
chmod 640 /var/backups/cotonti/dbbackdump/.log
chmod 640 /var/backups/cotonti/dbbackdump/.job.json
```

Никогда не выставляйте `777` — это открывает папку для записи любому пользователю системы.

### 5.4. Шаг 4: защита AJAX-эндпоинта

AJAX-эндпоинт (`index.php?r=dbbackdump`) уже защищён:

- проверкой авторизации (`cot_auth('plug', 'dbbackdump', 'A')`);
- проверкой XK-токена (`cot_check_xg()`).

**Что можно усилить:**

- Добавить HTTP Basic Auth на `/index.php?r=dbbackdump` через `.htaccess` (двойная защита).
- Ограничить доступ по IP в `.htaccess`:
  ```apache
  <If "%{QUERY_STRING} =~ /r=dbbackdump/">
      Require ip 203.0.113.42
      Require ip 198.51.100.0/24
  </If>
  ```
- Вести лог всех запросов к AJAX-эндпоинту.

### 5.5. Шаг 5: XK-токены и CSRF

Cotonti использует XK-токены (аналог CSRF-токенов) для всех действий, изменяющих состояние. Плагин проверяет токен на **каждом** AJAX-запросе через `cot_check_xg()`.

**Что это даёт:** даже если злоумышленник обманом заставит админа открыть вредоносную страницу, браузер не сможет выполнить запрос без правильного XK.

**Что можно улучшить:**

- Убедитесь, что `Cot::$sys['xk']` **не** утекает в JS-консоль / сторонние скрипты.
- Не отключайте `cot_check_xg()` ни при каких обстоятельствах.
- Если вы используете CDN или сторонние виджеты — проверьте, что они не читают `data-xk` атрибут.

### 5.6. Шаг 6: отдельный пользователь MySQL

Не используйте root MySQL для сайта. Создайте отдельного пользователя:

```sql
CREATE USER 'cotonti_backup'@'localhost' IDENTIFIED BY 'strong_password_here';
GRANT SELECT, LOCK TABLES, SHOW VIEW, EVENT, TRIGGER ON `your_db`.* TO 'cotonti_backup'@'localhost';
-- Для восстановления также нужны:
GRANT INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, INDEX, REFERENCES ON `your_db`.* TO 'cotonti_backup'@'localhost';
FLUSH PRIVILEGES;
```

Пропишите этого пользователя в конфиге Cotonti (`datas/config.php` → `$cfg['mysqluser']`, `$cfg['mysqlpassword']`).

**Преимущество:** если пароль утечёт через дамп/лог, злоумышленник не получит root-доступ.

### 5.7. Шаг 7: безопасность mysqldump

Плагин передаёт пароль MySQL через переменную окружения `MYSQL_PWD`, а не через командную строку. Это значит, что **пароль не виден в `ps aux`**.

Проверьте, что на сервере:

- `mysqldump` не имеет suid-бита (`ls -l $(which mysqldump)` — не должно быть `s` в правах);
- `proc_open` и `exec` разрешены в `disable_functions` (если нет — используется pure-PHP);
- версия `mysqldump` ≥ версии MySQL-сервера (иначе возможны проблемы с совместимостью).

### 5.8. Шаг 8: HTTPS и заголовки

Плагин работает по тому же протоколу, что и админка. **Обязательно** используйте HTTPS:

- без HTTPS XK-токен и содержимое дампа могут быть перехвачены;
- куки админа передаются в открытом виде (если не установлен флаг `Secure`).

Убедитесь, что:

- на сервере стоит валидный TLS-сертификат (Let's Encrypt);
- HTTP редиректит на HTTPS;
- куки сессии имеют флаги `Secure`, `HttpOnly`, `SameSite=Lax` (или `Strict`).

### 5.9. Шаг 9: регулярный аудит

Раз в месяц:

1. Проверьте `.log` на ошибки и подозрительные записи.
2. Проверьте список бэкапов — нет ли лишних файлов.
3. Проверьте `.htaccess` — не изменён ли.
4. Проверьте права на папку — не `777` ли.
5. Проверьте, что ротация работает (старые файлы удаляются).
6. Сделайте тестовое восстановление на **отдельной** копии сайта (staging).

### 5.10. Шаг 10: резервное копирование резервных копий

**Золотое правило:** 3-2-1.

- **3** копии данных;
- **2** разных носителя;
- **1** копия вне офиса (вне сервера).

Минимум: раз в неделю скачивайте свежий бэкап и складывайте:

- на локальный компьютер;
- в облако (Яндекс.Диск, Google Drive, Dropbox, S3);
- на резервный сервер.

Автоматизировать можно через cron:

```bash
# Каждый день в 04:00 забирать все свежие дампы
0 4 * * * rsync -avz --remove-source-files user@site:/var/backups/cotonti/dbbackdump/ /home/backup/cotonti/
```

---

## 6. Пошаговое руководство по использованию

### 6.1. Создание резервной копии

1. Откройте **Инструменты → DB Backup**.
2. Убедитесь, что ни один процесс не идёт (прогресс-бар скрыт).
3. Нажмите **«Создать бэкап»**.
4. Появится прогресс-бар и кнопка **«Отменить»**.
5. Дождитесь завершения — статус станет `done`, прогресс 100%, страница перезагрузится.
6. Новый бэкап появится в таблице сверху.

**Сколько это длится?** Зависит от размера БД и выбранного движка:

| Размер БД | mysqldump | pure-PHP |
|-----------|-----------|----------|
| 10 МБ     | 1-2 сек   | 3-5 сек  |
| 100 МБ    | 5-15 сек  | 30-60 сек |
| 1 ГБ      | 1-2 мин   | 5-15 мин |
| 10 ГБ     | 10-20 мин | 1-3 часа |

### 6.2. Скачивание бэкапа

1. Найдите нужный файл в таблице.
2. Нажмите **«Скачать»** — файл начнёт скачиваться.
3. Файл отдаётся как `application/gzip` с заголовком `Content-Disposition: attachment`.

**Внимание:** скачивание идёт через AJAX-эндпоинт, то есть через PHP. Это значит:

- если у вас лимит `max_execution_time = 30` и файл скачивается дольше — процесс может быть убит;
- для больших файлов (>1 ГБ) лучше использовать SFTP/rsync.

### 6.3. Восстановление из бэкапа

⚠️ **Восстановление полностью перезаписывает текущую БД.** Все данные, появившиеся после создания бэкапа, будут потеряны.

1. **Включите режим обслуживания.** В Cotonti это делается через админку (Настройки → Основные → Режим обслуживания) или вручную.
2. Убедитесь, что у вас есть **актуальный** бэкап (сделан только что) — на случай, если восстановление пойдёт не так.
3. Откройте **Инструменты → DB Backup**.
4. Найдите в таблице нужный бэкап.
5. Нажмите **«Восстановить»**.
6. Подтвердите действие в диалоге.
7. Дождитесь завершения прогресса — статус станет `done`.
8. **Проверьте `.log`** на ошибки SQL.
9. Зайдите на сайт, проверьте ключевые страницы.
10. Выключите режим обслуживания.

**Если восстановление упало на середине:** часть таблиц уже перезаписана, часть нет. Единственный способ гарантированно починить — снова запустить восстановление из того же бэкапа. Не пытайтесь «доделать руками» — почти всегда получите несогласованные данные.

### 6.4. Удаление бэкапа

1. Найдите файл в таблице.
2. Нажмите **«Удалить»**.
3. Подтвердите действие.
4. Страница перезагрузится, файл исчезнет из списка.

**Внимание:** удаление необратимо. Файл физически стирается с диска.

### 6.5. Отмена операции

1. Если операция выполняется — доступна кнопка **«Отменить»**.
2. Нажмите её.
3. Плагин установит статус `cancelled` в `.job.json`.
4. Процесс дампа/restore увидит это при следующей проверке (каждые 50 запросов при restore, раз в таблицу при dump) и прервётся.
5. Файл бэкапа (при dump) будет удалён.

**Внимание:** отмена — это не мгновенный процесс. При restore может пройти несколько секунд, пока текущий батч запросов не завершится. При dump на больших таблицах — тоже.

---

## 7. Возможные проблемы и их решения

### 7.1. Плагин не создаёт директорию для бэкапов

**Симптом:** ошибка «Cannot create /path/to/datas/dbbackdump».

**Причины и решения:**

1. **Нет прав на родительскую директорию.**
   ```bash
   chmod 755 /path/to/datas
   ```
   Или укажите `backup_dir` в существующую директорию, куда есть права на запись.

2. **Директория вне открытых путей `open_basedir`.**
   Проверьте `phpinfo()` → `open_basedir`. Если путь не входит — укажите `backup_dir` внутри разрешённой зоны.

3. **Диск заполнен.**
   ```bash
   df -h
   ```
   Освободите место или перенесите папку.

4. **SELinux / AppArmor блокирует запись.**
   ```bash
   sudo restorecon -Rv /var/backups/cotonti/
   ```
   Или настройте политику.

### 7.2. mysqldump не найден

**Симптом:** в шапке отображается `pure-PHP (cursor)`, хотя `prefer_mysqldump = 1`.

**Причины и решения:**

1. **Неверный путь к `mysqldump`.**
   ```bash
   which mysqldump
   # /usr/bin/mysqldump
   ```
   Пропишите этот путь в настройках.

2. **`exec()` в `disable_functions`.**
   Проверьте `phpinfo()` → `disable_functions`. Если `exec` или `proc_open` там есть — используйте pure-PHP (просто отключите `prefer_mysqldump`).

3. **`mysqldump` не установлен.**
   ```bash
   sudo apt install mysql-client       # Debian/Ubuntu
   sudo yum install mysql              # CentOS/RHEL
   ```

4. **Нет прав на выполнение.**
   ```bash
   ls -l $(which mysqldump)   # должно быть -rwxr-xr-x
   ```

### 7.3. Таймаут и обрыв соединения

**Симптом:** процесс начинается, но через 30-60 секунд падает с ошибкой 504 Gateway Timeout или 500.

**Причины и решения:**

1. **`max_execution_time`.**
   Плагин вызывает `set_time_limit(0)`, но на некоторых хостингах это запрещено. Проверьте:
   ```bash
   php -i | grep max_execution_time
   ```
   Если стоит `30` и не переопределяется — обратитесь в поддержку хостинга.

2. **Nginx `fastcgi_read_timeout`.**
   ```nginx
   fastcgi_read_timeout 3600s;
   fastcgi_send_timeout 3600s;
   ```
   Перезагрузите nginx: `sudo systemctl reload nginx`.

3. **Apache `TimeOut`.**
   ```apache
   TimeOut 3600
   ```
   Или через `.htaccess`:
   ```apache
   <IfModule mod_reqtimeout.c>
       RequestReadTimeout header=0 body=0
   </IfModule>
   ```

4. **Cloudflare / CDN.**
   Cloudflare по умолчанию режет запросы >100 секунд. Включите **«Bypass Cache»** для URL `index.php?r=dbbackdump*` или отключите проксирование для админки.

5. **Балансировщик нагрузки.**
   Если сайт за LB — увеличьте `idle timeout` до 1 часа.

### 7.4. Большие базы данных

**Симптом:** дамп большой БД (>5 ГБ) падает, gzip-файл битый.

**Решения:**

1. **Используйте mysqldump.** Pure-PHP для 10+ ГБ — это часы работы. С mysqldump — минуты.
2. **Разбейте таблицы.** Если есть гигантские таблицы (логи, кеш) — исключите их из дампа или дампите отдельно.
3. **Увеличьте `memory_limit`.**
   ```ini
   memory_limit = 2048M
   ```
4. **Проверьте `tmpdir`.** При работе с большими таблицами MySQL может писать во временные файлы. Убедитесь, что места хватает:
   ```bash
   df -h /tmp
   ```

### 7.5. Ошибка 500 при дампе

**Симптом:** AJAX-запрос падает с HTTP 500, ничего не пишется в `.log`.

**Причины и решения:**

1. **Фатальная ошибка PHP.** Смотрите `error_log` PHP:
   ```bash
   tail -f /var/log/php/error.log
   ```
   Или в панели хостинга.

2. **Превышен `memory_limit`.** Увеличьте до 512-1024 МБ.

3. **`proc_open` не разрешён.** Отключите `prefer_mysqldump`.

4. **Ошибка парсинга SQL в pure-PHP.** Проверьте, что версия PHP ≥ 8.5.

### 7.6. Не восстанавливаются таблицы

**Симптом:** прогресс доходит до 100%, но данные не появились. В `.log` — ничего.

**Причина:** это была классическая проблема со сбросом `$i` в старых версиях плагина. Если у вас версия < 3.0.1 — обновитесь.

**Проверка:** в логе должно быть `RESTORE OK`. Если его нет — процесс упал молча, ищите причину в `error_log` PHP.

**Если версия ≥ 3.0.1 и всё равно не работает:**

1. Проверьте, что SQL-дамп валиден. Распакуйте gzip и посмотрите глазами:
   ```bash
   gunzip -c backup_*.sql.gz | head -100
   ```
2. Проверьте, что в дампе есть нужные таблицы:
   ```bash
   gunzip -c backup_*.sql.gz | grep -c "^INSERT INTO"
   ```
3. Проверьте `.log` на конкретные ошибки SQL. Если есть `SQL error` — плагин «проглотил» проблемный запрос. Найдите его по `SQL head:` и разберитесь вручную.

### 7.7. Memory limit exceeded

**Симптом:** `Allowed memory size of XXX bytes exhausted`.

**Решения:**

1. Увеличьте `memory_limit` до 1024 МБ.
2. Плагин уже ставит `ini_set('memory_limit', '1024M')`, но если хостинг блокирует `ini_set` — не поможет. Тогда используйте pure-PHP (не mysqldump) или разбейте БД.

### 7.8. Кракозябры вместо кириллицы

**Симптом:** после восстановления вместо русских букв — `????` или `ÐŸÑ€Ð¸Ð²ÐµÑ‚`.

**Причины и решения:**

1. **Дамп в другой кодировке.** Проверьте заголовок дампа:
   ```bash
   gunzip -c backup_*.sql.gz | head -5
   ```
   Должно быть `SET NAMES utf8mb4;`.

2. **База не в `utf8mb4`.** Проверьте:
   ```sql
   SHOW CREATE DATABASE my_db;
   ```
   Если кодировка не `utf8mb4` — плагин не виноват, проблема в исходной БД.

3. **Соединение не в `utf8mb4`.** Проверьте `datas/config.php` → `$cfg['mysqlcharset']`.

### 7.9. Прерванный дамп остался висеть

**Симптом:** `.job.json` содержит `status=running`, но никакой процесс не идёт. Кнопки «Создать бэкап» — disabled.

**Решение:** удалите `.job.json` вручную:

```bash
rm /path/to/backups/.job.json
```

**Внимание:** перед удалением убедитесь, что процесс **точно** не идёт (`ps aux | grep php`). Иначе вы удалите «мост» между процессом и UI, но процесс продолжит работу.

### 7.10. Прогресс-бар не двигается

**Симптом:** прогресс-бар застыл на 0% или на N%, не двигается.

**Причины и решения:**

1. **`setInterval` в JS остановился.** Проверьте консоль браузера на ошибки.
2. **AJAX-запрос `status` возвращает 403 или 500.** Проверьте Network в DevTools.
3. **XK-токен истёк.** Перезагрузите страницу.
4. **Файл `.job.json` не пишется.** Проверьте права на папку бэкапов (755) и на сам файл (640).
5. **Долгая таблица.** На больших таблицах прогресс может стоять минутами. Просто подождите.

---

## 8. Логи и диагностика

### 8.1. Где смотреть

| Что | Где |
|-----|-----|
| Лог плагина | `datas/dbbackdump/.log` |
| Текущее состояние | `datas/dbbackdump/.job.json` |
| PHP-ошибки | `/var/log/php/error.log`, `error_log` сайта |
| Ошибки MySQL | `/var/log/mysql/error.log` |
| Ошибки Apache | `/var/log/apache2/error.log` |
| Ошибки Nginx | `/var/log/nginx/error.log` |

### 8.2. Что смотреть в первую очередь

1. **`.job.json`** — какой статус.
2. **`.log`** — есть ли `SQL error`, `DUMP FAIL`, `RESTORE FAIL`.
3. **DevTools → Network** — какие AJAX-запросы идут, что возвращают.
4. **DevTools → Console** — есть ли JS-ошибки.
5. **`error_log` PHP** — есть ли fatal errors.

### 8.3. Включение подробного логирования

Cotonti умеет логировать SQL-запросы в режиме разработки. В `datas/config.php`:

```php
$cfg['debug_mode'] = true;
$cfg['devmode'] = true;
```

После этого все запросы плагина (включая restore) будут видны в дебаг-панели Cotonti с временем выполнения и stack trace.

**Внимание:** не оставляйте эти флаги включёнными на production.

---

## 9. FAQ — часто задаваемые вопросы

### Общее

**Q: Плагин делает бэкап по расписанию?**

A: Нет. Расписание — это задача cron, а не плагина. Настройте внешний cron, который будет дёргать AJAX-эндпоинт `start_dump` с валидным XK.

**Q: Плагин умеет бэкапить файлы (картинки, вложения)?**

A: Нет. Только БД. Для файлов используйте `tar`/`rsync`.

**Q: Плагин работает с PostgreSQL?**

A: Нет. Только MySQL и MariaDB.

**Q: Плагин работает на Cotonti Verona?**

A: Да, начиная с версии 3.0.0. Плагин рассчитан на Cotonti Verona 1.0.x (PHP 8.5).

**Q: Что делать, если хостинг запрещает `proc_open`?**

A: Плагин автоматически переключится на pure-PHP движок. Просто убедитесь, что `prefer_mysqldump` не мешает.

**Q: Можно ли восстановить отдельную таблицу?**

A: Штатно — нет. Но можно распаковать `.sql.gz` и вырезать нужный `INSERT INTO`, затем выполнить вручную через phpMyAdmin.

### Безопасность

**Q: Дампы доступны из браузера по прямой ссылке?**

A: Нет, если `.htaccess` или конфиг Nginx корректны. Проверьте вручную.

**Q: Что если `.htaccess` не работает (Nginx)?**

A: Добавьте `location ^~ /путь/к/бэкапам/ { deny all; }` в конфиг Nginx.

**Q: Пароль MySQL попадает в логи?**

A: Нет, плагин передаёт пароль через `MYSQL_PWD`, а не через аргументы командной строки.

**Q: Нужен ли HTTPS?**

A: Обязательно. Без HTTPS XK-токен и содержимое дампа могут быть перехвачены.

**Q: Можно ли давать доступ к плагину не-админам?**

A: Нет. Только админы с правом `plug.dbbackdump.A`.

### Использование

**Q: Сколько времени занимает создание бэкапа?**

A: Зависит от размера БД и движка. См. таблицу в разделе 6.1.

**Q: Можно ли запустить два дампа одновременно?**

A: Нет. Второй запрос вернёт статус первого.

**Q: Что делать, если дамп упал на середине?**

A: Проверьте `.log` и `error_log` PHP. Обычно это `memory_limit`, `max_execution_time` или ошибка SQL.

**Q: Что делать, если restore упал на середине?**

A: Запустите снова. Не пытайтесь «доделать руками».

**Q: Как отменить операцию?**

A: Кнопка «Отменить» в UI. Отмена срабатывает не мгновенно.

**Q: Где хранятся бэкапы?**

A: В папке, указанной в `backup_dir`. По умолчанию `datas/dbbackdump`.

**Q: Как изменить папку бэкапов?**

A: В настройках плагина.

**Q: Как изменить количество хранимых копий?**

A: Параметр `keep_backups`.

**Q: Как отключить ротацию?**

A: Поставить `keep_backups = 0`.

### Проблемы

**Q: Плагин не видит старые бэкапы.**

A: Проверьте расширение файла — только `.sql.gz`. Проверьте права на чтение.

**Q: Прогресс-бар не двигается.**

A: Проверьте Network в DevTools. Возможно, истёк XK-токен — перезагрузите страницу.

**Q: Ошибка «Call to undefined method CotDB::exec()».**

A: Это баг старых версий плагина. Обновитесь до 3.0.1+. В новых версиях везде используется `CotDB::query()`.

**Q: Восстановление прошло, но данные не появились.**

A: Проверьте `.log` на `SQL error`. Скорее всего, один из запросов упал. Найдите по `SQL head:` и разберитесь вручную.

**Q: Кракозябры после восстановления.**

A: Проверьте кодировку БД и соединения (`utf8mb4`).

**Q: Долго восстанавливается большая таблица.**

A: Нормально. Pure-PHP восстановление 10+ ГБ может занимать часы. Используйте mysqldump для дампа и `mysql < backup.sql` через SSH для восстановления.

---

## 10. Обновление плагина

1. **Сделайте бэкап БД** штатным способом.
2. Скачайте новую версию с GitHub.
3. В админке Cotonti → Расширения → dbbackdump → **«Обновить»**.
4. Если обновление через админку недоступно — распакуйте поверх старой папки, сохранив `datas/dbbackdump/` с бэкапами.
5. Проверьте настройки плагина — иногда добавляются новые параметры.
6. Сделайте тестовый дамп для проверки.

---

## 11. Удаление плагина

1. Сделайте финальный бэкап БД.
2. Скачайте все нужные бэкапы из папки `datas/dbbackdump/` — **при удалении плагина они не удаляются**, но лучше перестраховаться.
3. В админке Cotonti → Расширения → dbbackdump → **«Удалить»**.
4. Удалите папку `/plugins/dbbackdump/` вручную, если она осталась.
5. Удалите папку `datas/dbbackdump/` вручную, если она не нужна.

---

## 12. Дорожная карта

- [ ] CLI-режим для запуска из cron без HTTP.
- [ ] Хранение бэкапов в S3-совместимых хранилищах.
- [ ] Шифрование дампов на лету (age, gpg).
- [ ] Поддержка PostgreSQL.
- [ ] Выборочное восстановление отдельных таблиц.
- [ ] Дифференциальные дампы.
- [ ] Веб-интерфейс для просмотра `.log`.
- [ ] Уведомления по email после завершения дампа.

---

## 13. История изменений

### v3.0.1 (2026-10-16)

- Исправлен баг с парсером SQL в `dbbackdump_run_restore()`: сброс `$i` внутри цикла `fread` приводил к молчаливому пропуску INSERT'ов.
- Улучшено логирование ошибок SQL — теперь пишется `SQL head` (первые 300 символов проблемного запроса).
- Верстка админки переведена на Bootstrap 5.3.
- Все хардкодные русские строки вынесены в `.lang.php`.
- Исправлены устаревшие требования: PHP 8.5, Cotonti Verona 1.0.x.

### v3.0.0 (2026-10-01)

- Полностью переписан с нуля.
- Два движка: mysqldump и pure-PHP cursor.
- Потоковое восстановление без загрузки в память.
- Прогресс в реальном времени через AJAX.
- Отмена операций.
- Автоматическая защита папки бэкапов.

---

## 14. Участие в разработке

Pull-request'ы приветствуются. Перед отправкой:

1. Форкните репозиторий.
2. Создайте ветку `feature/your-feature` или `fix/your-bug`.
3. Следуйте PSR-12.
4. Добавьте тесты, если возможно.
5. Обновите `README.md` и `CHANGELOG`.
6. Отправьте PR с описанием: что, зачем, как проверить.

---

## 15. Лицензия

BSD 3-Clause. См. `License.txt`.

---

## 16. Контакты и поддержка

- **GitHub Issues:** [github.com/webitproff/dbbackdump-cotonti/issues](https://github.com/webitproff/dbbackdump-cotonti/issues)
- **Cotonti Forum:** [abuyfile.com/ru/forums/cotonti/custom/plugs](https://abuyfile.com/ru/forums/cotonti/custom/plugs)
- **Author:** webitproff
