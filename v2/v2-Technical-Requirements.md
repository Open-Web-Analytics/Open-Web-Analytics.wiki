> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Technical Requirements|Technical-Requirements]].

## Summary

| Requirement | 2.0 |
|---|---|
| PHP | **8.2 or later** |
| Database server | **MySQL 8.0.21 or later, or MariaDB 10.11 or later** |
| Web server | Apache HTTP Server 2.4, or another server configured to match OWA's `.htaccess` |
| Cron | **Required**: one entry, every minute |
| [Disk space](#disk-space) | Each event is stored twice |

## Server operating system

OWA runs on Linux and other UNIX systems, and is tested on Linux.

## Web server

**Apache HTTP Server 2.4** runs OWA with the `.htaccess` file it ships. The file uses these modules:

| Module | Used for |
|---|---|
| `mod_authz_core` | Serving only OWA's entry points (`index.php`, `log.php`, `install.php`, `blank.php`), `api/` and `public/`, and denying the rest of the tree, which includes `owa-config.php` |
| `mod_rewrite` | The REST API's `api/` URLs |
| `mod_setenvif` | Passing the `Authorization` header to PHP, for [[application passwords\|v2-Application-Passwords]] |
| `mod_headers`, or failing that `mod_expires` | `Cache-Control: no-cache` on the tracker files. With `mod_headers`, a year's caching for the screens' versioned scripts and stylesheets |
| `mod_deflate`, optional | Compressing scripts, stylesheets and SVG |

Apache reads `.htaccess` only when `AllowOverride` permits it. The access rules need `AuthConfig`, and the rewrite, environment and header rules need `FileInfo`. Set `AllowOverride AuthConfig FileInfo`, or `AllowOverride All`, for OWA's directory.

On any other server, write the same rules into its configuration:

- serve only the entry points, `api/` and `public/`, and deny every other path
- serve `index.php` for the installation's root URL
- send a request for `api/<path>` that matches no file to `api/index.php?owa_rest_params=<path>`, keeping the query string
- redirect `modules/base/js/owa.tracker-combined-min.js` and `modules/base/dist/owa.tracker.js`, the tracker paths older tags load, to `public/base/dist/owa.tracker.js` with a **301**, keeping the scheme the browser used
- send `Cache-Control: no-cache` for the `.js` files in `public/tracker/` and `public/base/dist/` requested without a `version=` parameter
- optionally, send `Cache-Control: public, max-age=31536000, immutable` for the `.js` and `.css` files under `public/` requested with a `version=` parameter, and compress JavaScript, CSS and SVG, but not JSON

### Caching

OWA's `.htaccess` sends the cache headers below on Apache. On another server, or behind a proxy or CDN that sets its own headers, send them yourself.

| Files | Header | Without it |
|---|---|---|
| The tracker: each Profile's bundle, `public/tracker/<site id>.js`, and `public/base/dist/owa.tracker.js`, requested without `version=` | **Required**: `Cache-Control: no-cache` (or `max-age=0`) | Browsers keep their copy, and a change to a Profile's tracking settings reaches a returning visitor only when that copy expires, which can take days |
| The screens' scripts and stylesheets: `.js` and `.css` under `public/` requested with `version=` | Optional: `Cache-Control: public, max-age=31536000, immutable` | Browsers ask for them again more often |

`no-cache` does not stop browsers caching the tracker. They keep the file and check it on each page view, and an unchanged file answers **304 Not Modified**.

On Apache, the tracker's header needs `mod_headers`, or failing that `mod_expires`, which also needs `Indexes` in `AllowOverride`. The screens' header needs `mod_headers`.

Publishing a Profile's tracker fetches its bundle from the installation's public URL and reads the header back. When the header is missing, the [[Tracking Tag|v2-Tracking-Tag#status]] screen says so, and **System Health** shows **Cached by browsers**. It shows **Cache header unknown** when the fetch fails.

## PHP

**PHP 8.2 or later** is required. OWA is tested on PHP 8.2, 8.3, 8.4 and 8.5.

### PHP extensions

A database driver, **either** of these:

- `pdo_mysql`
- `mysqli`

OWA uses `pdo_mysql` where it is present and falls back to `mysqli`.

And these:

<!-- BEGIN GENERATED: php-extensions -->

| Extension | Used for |
|---|---|
| `json` | Encoding stored report definitions and API responses. |
| `mbstring` | Handling non-ASCII page titles, URLs and search terms. |
| `pcre` | Matching URLs, goal conditions and constraint values. |
| `zlib` | Compressing and reading session recordings. |

<!-- END GENERATED: php-extensions -->

The MaxMind GeoIP module's [`geoip-update-db`](v2-Command-Line-Interface#geoip-update-db) also needs `phar`, to unpack the database it downloads.

### What the install wizard checks

After its welcome screen, the install wizard checks each of these. When one fails, it lists every result with what to do about each failure:

<!-- BEGIN GENERATED: environment-checks -->

| Check | Passes when |
|---|---|
| **PHP version** | PHP is 8.2 or later. |
| **64-bit PHP** | PHP is a 64-bit build. |
| **Database driver** | `pdo_mysql`, or `mysqli` built with mysqlnd, is loaded. |
| **PHP extension: json** | `json` is loaded. |
| **PHP extension: mbstring** | `mbstring` is loaded. |
| **PHP extension: pcre** | `pcre` is loaded. |
| **PHP extension: zlib** | `zlib` is loaded. |
| **Data directory** | The data directory exists: `owa-data/` in the OWA directory, or `OWA_DATA_DIR`. |
| **Log directory** | `logs/` in the data directory is writable. |
| **Configuration file** | `owa-config.php` exists and is readable, or its directory is writable. |
| **Dependencies** | `vendor/` exists. |
| **Built assets** | The JavaScript and CSS have been built. |

<!-- END GENERATED: environment-checks -->

When `owa-config.php` exists, the wizard also checks the **Database connection**: OWA connects with the settings in that file. It then checks the database's [time zone tables](#time-zone-tables): without them it shows a warning and the install goes on.

The **System Health** screen and [`instance-info`](v2-Command-Line-Interface#instance-info) run the same checks on a working installation.

## Database server

<!-- BEGIN GENERATED: database-servers -->

| Server | Oldest supported |
|---|---|
| MySQL, and servers that report a MySQL version | 8.0.21 |
| MariaDB | 10.11 |

<!-- END GENERATED: database-servers -->

OWA is tested on MySQL 8.0 and MariaDB 10.11. A MySQL-compatible server that reports a MySQL version, such as Percona Server or Aurora MySQL 3, is held to the MySQL floor.

The version is checked before anything is written: by the install wizard's database step, by schema installation, and before the schema updates run. On an older server the install or upgrade stops with a message naming the version it found. **Upgrade the database server before upgrading OWA.**

### Time zone tables

The **Hour**, **Minute** and **Date + Hour** dimensions convert each event's time to the reporting timezone by its name, which the database server looks up in its time zone tables. Without the tables these three report **(not set)**. Every other report works.

**System Health**, the install wizard and [`core-install`](v2-Command-Line-Interface#core-install) warn when the tables are not loaded. Load them on the database server:

```
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root mysql
```

On a managed database, ask the hosting provider to load them.

The connection's own `time_zone` does not matter.

### SQL mode

OWA sets the session `sql_mode` on each connection. The server's own setting does not matter.

| `OWA_DB_SQL_MODE` | Session mode |
|---|---|
| Not defined | `STRICT_ALL_TABLES`. A value that does not fit its column is refused |
| `''` | Permissive. A value that does not fit is trimmed or converted |
| `null` | The server's configured mode |

### Row format

OWA creates its tables with `ROW_FORMAT=DYNAMIC`, whatever the server's `innodb_default_row_format`. The reporting cube cannot be created under `COMPACT` or `REDUNDANT`.

### Partitioning

The event tables and reporting cubes are partitioned by date. The `rotate-partitions` [[job|v2-Scheduled-Jobs]] keeps partitions ahead of the calendar.

### Disk space

OWA stores every event twice, in the raw event table and in its Property's reporting cube.

## Scheduled jobs

OWA needs **one cron entry** and the ability to run PHP from a shell:

```
* * * * * cd /path/to/owa && php cli.php cmd=schedule-run
```

**The [[cron entry|v2-Scheduled-Jobs]] is required.** Without it, an installation collects data but builds no reporting cube, and shows no reports.

Several maintenance commands run only from the [[command line|v2-Command-Line-Interface]].

## File system

The user PHP runs as needs to write:

- `owa-data/logs/`, which the install wizard checks
- `public/tracker/`, where Profiles' tracking bundles are published

Bundles are written by web requests, such as saving a Profile's tag settings, and by the scheduler. When the web server and cron run as different users, both need write access.

## Web browsers

The tracker runs in modern browsers, including Safari, Firefox, Chrome and Edge. It does not run in Internet Explorer.

## Installing from a Git checkout

A release package ships `vendor/` and the built JavaScript and CSS. A Git checkout needs both built, in the installation directory:

| Tool | Version | Command |
|---|---|---|
| Composer | 2 | `composer install` |
| Node.js and npm | Node.js 20 | `npm ci`, then `npm run build` |

`npm run build` builds the tracker and the scripts and styles of the admin and report screens.

## Changes from 1.x

- **[[Upgrading|Upgrading-from-1.x]]** is from 1.14 only, and runs from the command line.
- **Disk space**: about twice as much per event as 1.x. The upgrade keeps 1.x's tables until you drop them. Have about three times the size of 1.x's tracking tables free before starting, and [[estimate yours from the measured figures|Upgrading-from-1.x#storage]].
- **1.x tags** load the tracker from `modules/base/js/owa.tracker-combined-min.js` or `modules/base/dist/owa.tracker.js`. The 301 redirect under [Web server](#web-server) sends them to `public/base/dist/owa.tracker.js`.
