> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Installation]].

> **Upgrading a 1.x installation?** Do not run the installer. 2.0 upgrades from 1.14 only, with a one-time migration of 1.x history run from the command line. See [[Upgrading from 1.x|Upgrading-from-1.x]].

This page covers a new installation: getting the code, the install wizard or `cmd=install`, the cron entry, and the first Profile's tracking bundle.

## Before you begin

1. Check the server against [[Technical Requirements|v2-Technical-Requirements]]: a 64-bit PHP 8.2 or later, MySQL 8.0.21 or MariaDB 10.11 or later, and a web server that applies OWA's `.htaccess` rules or their equivalent.
2. Have the database details ready: host, port, user and password. Either create an empty database for OWA, or give the user permission to create one and let the wizard do it.
3. Read [[File System Permissions|v2-File-System-Permissions]]. The web server user, and the user that runs cron, both write to `owa-data/logs/` and `public/tracker/`. The rest of `owa-data/` is written by the user that runs cron only.

OWA creates its tables with the `owa_` prefix.

## 1. Get the code

### A release package

Download `owa_<version>_packaged.tar` from the [releases page](https://github.com/Open-Web-Analytics/Open-Web-Analytics/releases). It holds `vendor/` and the built JavaScript and CSS, so it needs neither Composer nor npm.

The tar holds OWA's files with no wrapping folder. Unpack it into a directory made for it, under your web server's document root:

```bash
mkdir /path/to/docroot/owa
tar -xf owa_<version>_packaged.tar -C /path/to/docroot/owa
```

**Do not use the "Source code (zip)" or "Source code (tar.gz)" links** that GitHub adds to every release. They are a snapshot of the repository, with no `vendor/` and no built assets, and the wizard's environment check reports both as missing.

### A Git checkout

```bash
git clone https://github.com/Open-Web-Analytics/Open-Web-Analytics.git /path/to/docroot/owa
cd /path/to/docroot/owa
git checkout <tag or branch>
composer install --no-dev --optimize-autoloader
npm ci
npm run build
```

| Step | Why |
|---|---|
| `composer install` | Installs `vendor/`, which is not committed. On a development checkout, leave out `--no-dev --optimize-autoloader`. |
| `npm ci`, `npm run build` | Builds `public/` (the tracker, and the scripts and styles of the admin and report screens) and the tracker build manifest under `modules/Base/build/`. None of them is committed. Without the manifest no Profile's tracking bundle can be published. |

The release package is built with Composer 2 and Node.js 20. See [[Technical Requirements|v2-Technical-Requirements#installing-from-a-git-checkout]] and [[Git and Github|v2-Git-and-Github]].

## 2. Run the install wizard

Open `https://example.com/path/to/owa/install.php`.

| Screen | What it asks |
|---|---|
| Welcome | Nothing. **Get started** runs the environment check. |
| Environment check | Shown only when a check fails. It lists every check, passed or not, with the fix for each failure: "One thing needs fixing before OWA can be installed. Sort it out and reload this page." The checks are listed on [[Technical Requirements\|v2-Technical-Requirements#what-the-install-wizard-checks]]. |
| **Configuration Settings** | **Public URL**, **Database Type**, **Database Host**, **Database Port**, **Database**, **Database User**, **Database Password**. Skipped when `owa-config.php` already exists and connects. |
| **Your first Property** | **Property Domain**, **Reporting Timezone**, **Admin User Name**, **Email Address**, **Password** |
| **Installation complete** | The admin user name, **Log in and get the tracking tag**, and the cron entry to add |

### Configuration Settings

| Field | Notes |
|---|---|
| **Public URL** | The URL of OWA's directory. It must begin with `http://` or `https://` and end with a slash. |
| **Database Type** | **MySQL / MariaDB**. OWA tells MySQL from MariaDB once it connects. |
| **Database Port** | 3306 when left empty. |
| **Database** | **Use an existing database for this install**, and type its name. Or **Let OWA create a new database for this install (CREATE permissions required)**: OWA creates `owa_org_<id>`, named for the install's Organization. The wizard refuses to create a database that already exists. |

**Continue** connects with these details and checks the server's version before writing anything. An older server is refused with a message naming the version found, such as "This database server is MySQL 5.7.44. OWA needs MySQL 8.0.21 or later …". On success the wizard writes `owa-config.php` from `owa-config-dist.php`, with the database details, the public URL and four new random keys and salts. See [[Configuration|v2-Configuration]].

If PHP cannot write to OWA's directory, copy `owa-config-dist.php` to `owa-config.php`, fill it in yourself, and reload the wizard. It skips this screen when the file connects.

### Your first Property

| Field | Notes |
|---|---|
| **Property Domain** | The website's domain, such as `www.example.com`, with no scheme. |
| **Reporting Timezone** | The zone each event's calendar day is worked out in. **Changing it later is not retroactive**: existing data keeps the day boundaries it was recorded with. When `OWA_TIMEZONE` is set in `owa-config.php`, the field shows that value and cannot be changed here. |
| **Admin User Name**, **Email Address**, **Password** | The first account, with the admin role. Password resets are sent to the address. The password must be at least 6 characters. |

**Continue** creates the tables, then saves the admin user, the first site, the timezone and the install-complete flag in one transaction. If that step fails, nothing from it is saved: the screen says "The install did not complete, and nothing was saved. Check the error log, then submit this form again."

The install creates:

| | Name |
|---|---|
| An Organization | My Organization |
| A Property | The domain you entered |
| An Observation Profile of that Property | Observation Profile 1 |

See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]].

Once the install is complete, `install.php` redirects to the public URL.

## Installing from the command line

`cmd=install` does what the wizard's last step does. **`owa-config.php` must exist first**: copy `owa-config-dist.php` and fill in the database settings, the public URL and the four keys and salts. Each key wants a long random string, such as the output of:

```bash
php -r 'echo bin2hex(random_bytes(32)), "\n";'
```

The command takes no timezone. **Set `OWA_TIMEZONE` in `owa-config.php` before you run it**, or the install uses `America/Los_Angeles`.

```bash
php cli.php cmd=install user_id=admin password='<password>' email_address=admin@example.com domain=www.example.com
```

| Argument | |
|---|---|
| `user_id`, `password`, `email_address`, `domain` | Required |
| `description`, `site_family` | Optional, for the first site |
| `web-group` | The group the web server runs as. `owa-data/logs/` is given it, with group write and the setgid bit. Default: the OWA directory's group |

Run it as the user that will run cron. It leaves the data directory and its `conf/` writable by that user only, and `logs/` writable by the web server's group, changing only directories the user owns; see [[File System Permissions|v2-File-System-Permissions#when-the-two-accounts-differ]]. On success it prints the cron line to add. When the last step fails it prints "The install did not complete, and nothing was saved. Check the error log, then run this command again." See [[Command Line Interface|v2-Command-Line-Interface#install]].

## 3. Add the cron entry

**2.0 requires it.** Reports read a reporting cube that only a scheduled job builds, so without the cron entry OWA records events and shows no reports.

Add this to the crontab of the user that owns the OWA files:

```
* * * * * cd /path/to/owa && php cli.php cmd=schedule-run
```

The finish screen and `cmd=install` print the line with your installation's path. [[Automatic updates|v2-Automatic-Updates]] run as this user, so it must be able to write OWA's files; `cmd=install` warns when the user running it cannot write a directory of OWA's code.

After a minute, check the scheduler:

```bash
php cli.php cmd=schedule-status
```

Until the scheduler has run, every admin screen shows **OWA's Job Scheduler is not running.** See [[Scheduled Jobs|v2-Scheduled-Jobs]].

## 4. Check the first Profile's tracking bundle

The tag OWA gives you loads the Profile's **tracking bundle**, `public/tracker/<site id>.js`. The install publishes it. When it cannot be written then (no tracker build manifest, or `public/tracker/` not writable), a publish is queued and the scheduler writes it once the cause is fixed.

Sign in and open the Profile's **Tracking tag** tab. The **Tracker** row reads **Published** with a time once the file is written. If it reads **Waiting to publish.**, fix the cause, then run `php cli.php cmd=publish-trackers` or choose **Save and republish**.

## 5. Add the tag to your site

**Log in and get the tracking tag** opens the Profile's **Tracking tag** tab. Copy the tag into the `<head>` of every page. See [[Tracking Tag|v2-Tracking-Tag#adding-the-tag-to-your-site]]. For WordPress and other platforms, see [[Integration Plugins|v2-Integration-Plugins]].

The first report appears after the next cube build, within about five minutes of the first event. See [[Reporting Cubes|v2-Reporting-Cubes]].

## Re-installing

1. Drop every `owa_` table, the reporting cubes (`owa_event_<property id>`) among them. If the wizard created the database (`owa_org_<id>`), you can drop the database instead.
2. Delete the published bundles in `public/tracker/`.
3. Keep `owa-config.php` to install into the same database with the same keys, or delete it to enter new details. The wizard never overwrites an existing `owa-config.php`.
4. Open `install.php`, or run `cmd=install`.

## See also

- [[Configuration|v2-Configuration]]: `owa-config.php` and where settings live
- [[Updating|v2-Updating]]: moving to a newer 2.x release
- [[Troubleshooting|v2-Troubleshooting]]
