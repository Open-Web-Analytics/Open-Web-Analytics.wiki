> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Technical Requirements|Technical-Requirements]].

## What changed from 1.x

| | 1.x | 2.0 |
|---|---|---|
| Database server | MySQL 5.7 or later | **MySQL 8.0.21 or later, or MariaDB 10.11 or later**, checked before any table is written |
| Cron | Recommended | **Required**: reports are built by a scheduled job |
| Disk space | | Roughly twice as much per event; see [Disk space](#disk-space) |
| Upgrading | From any earlier 1.x | **From 1.14 only** |

## Server Operating System

OWA should run under UNIX and most Windows operating systems. More extensive
testing has been done on UNIX.

## Web Server

**Apache HTTP Server 2.x** is supported. OWA can run under nginx, but you will
need to convert the rules in OWA's `.htaccess` file into nginx location rules.

### Cache headers for the tracking tag

Each Profile's tracking bundle (`public/tracker/<site id>.js`) and the generic
tracker (`public/base/dist/owa.tracker.js`) keep one URL for life, so browsers
must revalidate them on every page view or a settings change can take days to
reach returning visitors. OWA's `.htaccess` sends `Cache-Control: no-cache` for
them. On Apache that needs:

- `AllowOverride` for OWA's directory, so `.htaccess` is read, and
- `mod_headers`, or failing that `mod_expires`.

On any other server, send `Cache-Control: no-cache` for `public/tracker/` and
`public/base/dist/` yourself.

OWA checks the header it actually gets back when it publishes a bundle. The
Tracking Tag screen and the System Health screen both say when it is missing.

## PHP

**PHP 8.2 or later** is required.

### Required PHP Extensions

A database driver, **either** of these:

* `pdo_mysql`
* `mysqli`

OWA uses `pdo_mysql` where it is present and falls back to `mysqli`.

And these three, which the installer checks individually:

| Extension | Used for |
|-----------|----------|
| `json` | Stored report definitions and API responses. |
| `mbstring` | Non-ASCII page titles, URLs and search terms. |
| `pcre` | Matching URLs, goal conditions and constraint values. |

The install wizard's first screen checks all of the above, and that the log and
cache directories are writable, and names anything that is missing.

## Databases

**MySQL 8.0.21 or later, or MariaDB 10.11 or later.**

These floors come from features the code uses:

| Feature | Used for | MySQL |
|---|---|---|
| Window functions | Session values in the cube build | 8.0.2 |
| `CAST(… AS DOUBLE)` | Numeric custom-dimension values | 8.0.17 |
| `JSON_VALUE` | Custom dimensions in the cube build | 8.0.21 |

MariaDB had these earlier. 10.11 is its oldest long-term release still
supported.

The version is checked before anything is written: by the install wizard's
database step, by schema installation, and before any update runs. On an older
server the install or upgrade stops with a message naming the version it found.
**Upgrade the database server before upgrading OWA.**

### SQL mode

OWA sets its own session `sql_mode` on connect, so the server's configured mode
does not need changing. It defaults to `STRICT_ALL_TABLES`: the database refuses
a value that does not fit rather than silently trimming or coercing it.

If a third-party module starts reporting rejected writes, you can restore the old
permissive behaviour while you deal with it:

```php
define( 'OWA_DB_SQL_MODE', '' );
```

### Row format

OWA creates its tables with `ROW_FORMAT=DYNAMIC`, stated in the `CREATE TABLE`
rather than taken from the server's `innodb_default_row_format`. The reporting
cube has many long text columns, and under `COMPACT` or `REDUNDANT` the server
refuses to create it. Nothing needs configuring.

### Partitioning

The event tables and reporting cubes are partitioned by date. This needs no
configuration. A `rotate-partitions` job keeps partitions ahead of the calendar;
see [[Scheduled Jobs|v2-Scheduled-Jobs]].

### Disk space

2.0 stores every event twice, once in the raw event table and again in its
Property's reporting cube, so it needs **about twice the space per event** that
1.x did. An upgrade from 1.x holds 1.x's tables as well until you drop them:
have about three times the size of 1.x's tracking tables free before starting. See
[[Upgrading from 1.x|Upgrading-from-1.x#storage]] for measured figures and how
to estimate yours.

## Scheduled Jobs

OWA needs **one cron entry** and the ability to run PHP from a command shell.

```
* * * * * cd /path/to/owa && php cli.php cmd=schedule-run
```

**In 2.0 this is not optional.** Reports read a reporting cube that only the
scheduler builds, so without the cron entry an installation collects data and
shows no reports. See [[Scheduled Jobs|v2-Scheduled-Jobs]].

Upgrading from 1.x and some maintenance commands also run only from the command
line.

## File system

The user PHP runs as needs to write:

- the log and cache directories (checked by the installer), and
- `public/tracker/`, where Profiles' tracking bundles are published. Bundles are
  written by web requests (saving a Profile) and by the scheduler, so both users
  need write access if they differ.

## Web Browsers

**All modern web browsers** are supported, including Safari, Firefox, Chrome and
Edge. The tracker is untranspiled modern JavaScript and does not run in Internet
Explorer.

## Development Requirements

These are only needed if you plan to install OWA from a Git checkout rather than a
release package.

### Composer

OWA uses Composer to manage PHP package dependencies.

### npm / webpack

npm and webpack (5 or later) are used to build OWA's JavaScript, including the
tracker. A release package ships the built files.
