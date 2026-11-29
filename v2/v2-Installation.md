> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Installation]].

There are three ways to install OWA:

| | Get the code | Install |
|---|---|---|
| [[1. From a Git checkout\|v2-Installation#1-from-a-git-checkout]] | `git clone`, then build with Composer and npm | `cmd=core-install`, or the web wizard |
| [[2. Release package, command line\|v2-Installation#2-release-package-command-line]] | Unpack the release package | `cmd=core-install` |
| [[3. Release package, web wizard\|v2-Installation#3-release-package-web-wizard]] | Unpack the release package | `install.php` in a browser |

Each way then needs the steps under [[After installing|v2-Installation#after-installing]]: the cron entry, the first Profile's tracking bundle, and the tag.

## Before you begin

1. Check the server against [[Technical Requirements|v2-Technical-Requirements]]: a 64-bit PHP 8.2 or later, MySQL 8.0.21 or MariaDB 10.11 or later, and a web server that applies OWA's `.htaccess` rules or their equivalent.
2. Have the database details ready: host, port, user and password. Either create an empty database for OWA, or give the user permission to create one and let the wizard do it.
3. Read [[File System Permissions|v2-File-System-Permissions]]. The web server user, and the user that runs cron, both write to `owa-data/logs/` and `public/tracker/`. The rest of `owa-data/` is written by the user that runs cron only.

OWA creates its tables with the `owa_` prefix.

## 1. From a Git checkout

```bash
git clone https://github.com/Open-Web-Analytics/Open-Web-Analytics.git /path/to/docroot/owa
cd /path/to/docroot/owa
git checkout <tag or branch>
composer install --no-dev
npm ci
npm run build
```

| Step | What it does |
|---|---|
| `composer install` | Installs `vendor/`, which is not committed. On a development checkout, leave out `--no-dev`. Do not add `--optimize-autoloader`: its class map holds the files of the commit it was made at, and after a `git pull` that removes a class it points at a file that no longer exists. |
| `npm ci`, `npm run build` | Builds `public/` (the tracker, and the scripts and styles of the admin and report screens) and the tracker build manifest under `modules/Base/build/`. None of them is committed. Without the manifest no Profile's tracking bundle can be published. |

The versions of Composer and Node.js these need are on [[Technical Requirements|v2-Technical-Requirements#installing-from-a-git-checkout]].

Then install from the command line, as in [[Install with cmd=core-install|v2-Installation#install-with-cmdcore-install]], or with the web wizard, as in [[Run the install wizard|v2-Installation#run-the-install-wizard]].

## 2. Release package, command line

### Unpack the release package

Download `owa_<version>_packaged.tar` from the [releases page](https://github.com/Open-Web-Analytics/Open-Web-Analytics/releases). It holds `vendor/` and the built JavaScript and CSS. Composer and npm are not needed.

The tar holds OWA's files with no wrapping folder. Unpack it into a directory made for it, under your web server's document root:

```bash
mkdir /path/to/docroot/owa
tar -xf owa_<version>_packaged.tar -C /path/to/docroot/owa
```

**Do not use the "Source code (zip)" or "Source code (tar.gz)" links** that GitHub adds to every release. They are a snapshot of the repository, with no `vendor/` and no built assets, and the wizard's environment check reports both as missing.

### Install with `cmd=core-install`

**`owa-config.php` must exist first**: copy `owa-config-dist.php` and fill in the database settings, the public URL and the four keys and salts. Each key wants a long random string, such as the output of:

```bash
php -r 'echo bin2hex(random_bytes(32)), "\n";'
```

The command takes no timezone. **Set `OWA_TIMEZONE` in `owa-config.php` before you run it**, or the install uses `America/Los_Angeles`.

```bash
php cli.php cmd=core-install user_id=admin email_address=admin@example.com domain=www.example.com
```

| Argument | |
|---|---|
| `user_id`, `email_address`, `domain` | Required. Checked by the wizard's rules: a user name without the characters user names may not have, an email address that is one, a domain |
| `--password-stdin` | Read the admin's password from standard input, one line, instead of generating one. At least 6 characters and at most 72 bytes |
| `description`, `site_family` | Optional, for the first site |
| `web-group` | The group the web server runs as. `owa-data/logs/` is given it, with group write and the setgid bit. Default: the OWA directory's group |

The admin's password is generated unless `--password-stdin` is given, and printed once, last:

```
Admin password for "admin": <password>  Save it now; it is not shown again.
```

It is not written to the log. To choose it, pipe it in:

```bash
printf '%s\n' "$OWA_ADMIN_PASSWORD" | php cli.php cmd=core-install --password-stdin user_id=admin email_address=admin@example.com domain=www.example.com
```

`password=` is refused, and nothing is done: a password on the command line is seen by other users and kept in shell history.

Run it as the user that will run cron. It leaves the data directory and its `conf/` writable by that user only, and `logs/` writable by the web server's group, changing only directories the user owns; see [[File System Permissions|v2-File-System-Permissions#when-the-two-accounts-differ]]. On success it prints the cron line to add. When the last step fails it prints "The install did not complete, and nothing was saved. Check the error log, then run this command again." Run it again to finish the install. See [[Command Line Interface|v2-Command-Line-Interface#core-install]].

### Running `core-install` on an installed system

On an installed system `cmd=core-install` with no `--version` or `--file` runs four steps, in this order:

1. **Permissions.** The permission step, as on a new installation. `web-group=<group>` names the web server's group.
2. **Tables.** Each active module's missing tables are created from the current code. Tables that exist are not changed.
3. **Schema updates.** The pending schema updates are applied, as `cmd=core-update-schema` applies them. An update that fails stops the command: it exits non-zero and names the update, such as `base.76`.
4. **Tracking bundles.** The stale tracking bundles are republished, as `cmd=publish-trackers` republishes them.

It does not change the admin or the sites. It prints each step's outcome:

```
Permissions: nothing to change
Tables: created owa_login_failure
Schema updates: applied
Tracking bundles: 0 published, 1 current, 0 failed, 0 removed
Admin "admin": already exists, not changed
Site: already exists, not changed
```

It runs while updates are pending. Setup arguments given to an installed system are ignored, and it says so. With `--version` or `--file` it installs a release's code instead; see [[Automatic Updates|v2-Automatic-Updates#installing-by-hand]]. Before OWA is installed, `--version` and `--file` are refused: "OWA is not installed yet. Run core-install with the admin and site arguments first."

### Tables with no recorded schema version

On an installation whose install is complete, a module whose tables exist but whose schema version is not recorded is in an unknown state: nothing says which updates its tables have had. `cmd=core-install`, `cmd=core-update-schema`, the updates screen and module activation (`cmd=activate` and the Modules screen) refuse it, change nothing, and say:

```
Module domstream has tables but no recorded schema version, so the state of its tables is unknown. Run php cli.php cmd=core-install --force to move them aside and install the module fresh.
```

`cmd=core-install --force`, with no `--version` or `--file`, renames each of that module's tables to `<table>_before_<yyyymmddHHMMSS>`, creates its tables again, records its schema version, and then runs the four steps. It prints each rename:

```
Moved aside: owa_domstream_chunk is now owa_domstream_chunk_before_20261128120000
Moved aside: owa_domstream_payload is now owa_domstream_payload_before_20261128120000
Module domstream: installed fresh
```

When the module is Base, this is a new installation. The setup arguments `user_id=`, `email_address=` and `domain=` are required, as for a new installation. The tables of every active module are moved aside, OWA is installed as new, and the other active modules are installed fresh after it.

Before the install is complete, the tables are from an earlier attempt of the same install. Submitting the wizard's form again, or running `cmd=core-install` with the setup arguments again, creates the missing tables and finishes the install.

A new name that a table already has, or that is longer than 64 characters, is refused before anything is renamed. With no module in this state, `--force` says so and does nothing more than the four steps.

The renamed tables are not dropped. `cmd=tables-cleanup` lists them as old, and `cmd=backup scope=all` includes them. Drop them with `cmd=tables-cleanup --drop` once their rows are no longer needed.

### Repairing OWA's files

To repair OWA's code, for example after an upload that did not finish or a file changed by hand, install the release that is installed again. Name its tarball, with its `.sig` beside it:

```bash
php cli.php cmd=core-install --file=/path/to/owa_<version>_packaged.tar
```

Or name the version, and the tarball is downloaded through the update host:

```bash
php cli.php cmd=core-install --version=<version>
```

Each file that is missing or differs from the release is copied. In each directory the release ships, files it does not ship are deleted, as at an update; see [[Automatic Updates|v2-Automatic-Updates#what-is-kept]] for what is kept. `owa-data/` and `owa-config.php` are not changed. The installed version is the `version` field that `php cli.php cmd=version-info` prints.

## 3. Release package, web wizard

Unpack the release package as in [[2. Release package, command line|v2-Installation#unpack-the-release-package]].

### Run the install wizard

Open `https://example.com/path/to/owa/install.php`.

| Screen | What it asks |
|---|---|
| Welcome | Nothing. **Get started** runs the environment check. |
| Environment check | Shown only when a check fails. It lists every check, passed or not, with the fix for each failure: "One thing needs fixing before OWA can be installed. Sort it out and reload this page." The checks are listed on [[Technical Requirements\|v2-Technical-Requirements#what-the-install-wizard-checks]]. |
| **Configuration Settings** | **Public URL**, **Database Type**, **Database Host**, **Database Port**, **Database**, **Database User**, **Database Password**. Skipped when `owa-config.php` already exists and connects. |
| **Your first Property** | **Property Domain**, **Reporting Timezone**, **Admin User Name**, **Email Address**, **Password** |
| **Installation complete** | The admin user name, **Log in and get the tracking tag**, and the cron entry to add |

#### Configuration Settings

| Field | Notes |
|---|---|
| **Public URL** | The URL of OWA's directory. It must begin with `http://` or `https://` and end with a slash. |
| **Database Type** | **MySQL / MariaDB**, for either server. |
| **Database Port** | 3306 when left empty. |
| **Database** | **Use an existing database for this install**, and type its name. Or **Let OWA create a new database for this install (CREATE permissions required)**: OWA creates `owa_org_<id>`, named for the install's Organization. The wizard refuses to create a database that already exists. |

**Continue** connects with these details and checks the server's version before writing anything. An older server is refused with a message naming the version found, such as "This database server is MySQL 5.7.44. OWA needs MySQL 8.0.21 or later …". On success the wizard writes `owa-config.php` from `owa-config-dist.php`, with the database details, the public URL and four new random keys and salts. See [[Configuration|v2-Configuration]].

If PHP cannot write to OWA's directory, copy `owa-config-dist.php` to `owa-config.php`, fill it in yourself, and reload the wizard. It skips this screen when the file connects.

#### Your first Property

| Field | Notes |
|---|---|
| **Property Domain** | The website's domain, such as `www.example.com`, with no scheme. |
| **Reporting Timezone** | The zone each event's calendar day is worked out in. **Changing it later is not retroactive**: existing data keeps the day boundaries it was recorded with. When `OWA_TIMEZONE` is set in `owa-config.php`, the field shows that value and cannot be changed here. |
| **Admin User Name**, **Email Address**, **Password** | The first account, with the admin role. Password resets are sent to the address. The password must be at least 6 characters. On a page not served over HTTPS the step warns: "This page is not served over HTTPS. The password you enter travels unencrypted." It still installs. |

**Continue** creates the tables, then saves the admin user, the first site, the timezone and the install-complete flag in one transaction. If that step fails, nothing from it is saved: the screen says "The install did not complete, and nothing was saved. Check the error log, then submit this form again."

The install creates:

| | Name |
|---|---|
| An Organization | My Organization |
| A Property | The domain you entered |
| An Observation Profile of that Property | Observation Profile 1 |

See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]].

Once the install is complete, `install.php` redirects to the public URL.

## After installing

### Add the cron entry

**2.0 requires it.** Without the cron entry, OWA records events but builds no reporting cube, and shows no reports.

Add this to the crontab of the user that owns the OWA files:

```
* * * * * cd /path/to/owa && php cli.php cmd=schedule-run
```

The finish screen and `cmd=core-install` print the line with your installation's path. [[Automatic updates|v2-Automatic-Updates]] run as this user. It must be able to write OWA's files; `cmd=core-install` warns when the user running it cannot write a directory of OWA's code.

After a minute, check the scheduler:

```bash
php cli.php cmd=schedule-status
```

Until the scheduler has run, every admin screen shows **OWA's Job Scheduler is not running.** See [[Scheduled Jobs|v2-Scheduled-Jobs]].

### Check the first Profile's tracking bundle

The tag OWA gives you loads the Profile's **tracking bundle**, `public/tracker/<site id>.js`. The install queues it, and the scheduler writes it on its first run after the cron entry is added. Only the cron user writes `public/tracker/`. See [[File System Permissions|v2-File-System-Permissions]].

Sign in and open the Profile's **Tracking tag** tab. The **Tracker** row reads **Waiting to publish.** until the scheduler has run, then **Published** with a time. If it stays **Waiting to publish.**, check the scheduler (`php cli.php cmd=schedule-status`) and the queued job (`php cli.php cmd=jobs`). A bundle needs the tracker build manifest (`npm run build`). `php cli.php cmd=publish-trackers`, run as the cron user, writes the bundles at once.

### Add the tag to your site

**Log in and get the tracking tag** opens the Profile's **Tracking tag** tab. Copy the tag into the `<head>` of every page. See [[Tracking Tag|v2-Tracking-Tag#adding-the-tag-to-your-site]]. For WordPress and other platforms, see [[Integration Plugins|v2-Integration-Plugins]].

The first report appears after the next cube build, within about five minutes of the first event. See [[Reporting Cubes|v2-Reporting-Cubes]].

## Re-installing

1. Drop every `owa_` table, the reporting cubes (`owa_event_<property id>`) among them. If the wizard created the database (`owa_org_<id>`), you can drop the database instead.
2. Delete the published bundles in `public/tracker/`.
3. Keep `owa-config.php` to install into the same database with the same keys, or delete it to enter new details. The wizard never overwrites an existing `owa-config.php`.
4. Open `install.php`, or run `cmd=core-install`.

## See also

- [[Configuration|v2-Configuration]]: `owa-config.php` and where settings live
- [[Updating|v2-Updating]]: moving to a newer 2.x release
- [[Troubleshooting|v2-Troubleshooting]]

## Changes from 1.x

**Do not run the installer on a 1.x installation.** 2.0 upgrades from 1.14 only, with a one-time migration of 1.x history run from the command line. See [[Upgrading from 1.x|Upgrading-from-1.x]].
