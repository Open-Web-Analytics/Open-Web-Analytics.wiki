> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Updating]].

This page covers moving a 2.x installation to a newer 2.x release.

An update has two parts: replacing the code, then applying the updates the new code asks for.

An installation from a release package installs its own releases: patch and minor releases by default, major releases too when **Releases To Install** says so. See [[Automatic Updates|v2-Automatic-Updates]]. This page is for the rest: a release automatic updates do not install, a Git checkout, an installation with automatic updates off, and the schema updates themselves.

## Before you start

- Back up the database.
- Have shell access. Updates can be applied from the browser, but some must run from the command line.

## Updating from a release package

On an installation from a release package, one command downloads, checks and installs a release, the same way automatic updates do, with automatic updates on or off:

```bash
php cli.php cmd=core-install --version=<version>
```

It replaces OWA's files, deletes the files the release does not ship from the directories it ships, keeps your own, and puts the installed release back if the copy fails. The next `cli.php` run starts the new release and runs the schema updates and `cmd=publish-trackers`. It installs a release of any major version whose `upgrades_from` is the installed release or older; an older release needs `--force`. A release that needs a newer one installed first is refused, and names it. To do it yourself, replace the files as below. See [[Automatic Updates|v2-Automatic-Updates#installing-by-hand]].

### By hand

Download `owa_<version>_packaged.tar` from the [releases page](https://github.com/Open-Web-Analytics/Open-Web-Analytics/releases). It holds `vendor/` and the built JavaScript and CSS. There is no Composer or npm step. It unpacks into the current directory, with no wrapping folder.

These hold your installation's own files. The tar has none of them; its `owa-data/` holds only placeholder `index.php` files.

| Path | Holds |
|---|---|
| `owa-config.php` | The database settings, keys and constants |
| `owa-data/` | The error log, the file queue, downloaded user-agent patterns and GeoIP data. Not inside OWA's directory if `OWA_DATA_DIR` moves it |
| `public/tracker/` | Each Profile's published tracking bundle |
| `extensions/` | Modules of your own. Not in the tar |

#### Unpack alongside, then swap

```bash
# 1. Keep the current install.
cp -a /path/to/owa /path/to/owa-backup

# 2. Unpack the release into an empty directory.
mkdir /tmp/owa-new
tar -xf owa_<version>_packaged.tar -C /tmp/owa-new

# 3. Carry your own files into it.
cp -a /path/to/owa/owa-config.php /tmp/owa-new/
cp -a /path/to/owa/owa-data       /tmp/owa-new/
cp -a /path/to/owa/public/tracker /tmp/owa-new/public/
cp -a /path/to/owa/extensions     /tmp/owa-new/   # if you have one

# 4. Swap.
mv /path/to/owa /path/to/owa-previous
mv /tmp/owa-new /path/to/owa

# 5. Create missing tables, apply the schema updates, republish the bundles.
cd /path/to/owa
php cli.php cmd=core-install
```

Step 5 runs the four steps of [[`core-install` on an installed system|v2-Installation#running-core-install-on-an-installed-system]]: the permissions, the missing tables, the pending schema updates and the stale tracking bundles.

Before step 4, this lists what the old install has that the new release does not:

```bash
diff -rq /path/to/owa /tmp/owa-new | grep '^Only in /path/to/owa'
```

Check that ownership and permissions are what the web server and the cron user need; see [[File System Permissions|v2-File-System-Permissions]]. If PHP runs with `opcache.validate_timestamps=0`, reload PHP-FPM after the swap.

**If you do not carry `public/tracker/` across, every tracking tag answers 404** until the bundles are published again. Step 5 republishes them.

With `OWA_QUEUE_TRACKING_EVENTS` on, beacons that arrive between step 3 and step 4 are queued in the old directory's `owa-data/logs/`. Copy `owa-data/` as close to the swap as you can, or set `OWA_DATA_DIR` to a directory outside OWA's.

#### Why not unpack over the top

Unpacking over the existing install keeps your files, and leaves behind the files the new release deleted. To remove them, install the same release again from its tarball, with its `.sig` beside it:

```bash
php cli.php cmd=core-install --file=/path/to/owa_<version>_packaged.tar
```

In each directory the release ships, `modules/` among them, it deletes the files the release does not ship, so a module dropped from a release goes too. `extensions/` is left as it is.

## Updating a Git checkout

```bash
cd /path/to/owa
git pull                     # or: git fetch && git checkout <tag>
composer install --no-dev
npm ci
npm run build
php cli.php cmd=core-install
```

| Step | What it does |
|---|---|
| `composer install` | Brings `vendor/` in line with `composer.lock`, and regenerates the autoloader |
| `npm ci`, `npm run build` | Builds `public/` and the tracker build manifest. Neither is committed, and a pull does not update them |
| `cmd=core-install` | Creates missing tables, applies the schema updates, and republishes the stale bundles |

**Use `composer install`, not `composer update`**, and `npm ci`, not `npm update`. `install` and `ci` install the versions in the lock files. `update` resolves new versions of everything.

**Run `composer install` after every pull**, even when no dependency changed. Otherwise, after a pull that removes or renames a class, PHP logs a warning that the old file could not be opened. `composer dump-autoload` on its own also fixes it.

Run `cmd=core-install` straight after the build. Until it has run, the admin screens show the updater.

## Applying updates

New code can ask for two kinds of update:

| Kind | When |
|---|---|
| **Schema updates** | A module's code is ahead of the schema version recorded for it |
| **A new tracker build** | The built tracker differs from the one the installation was last updated with. This counts as a pending update for Base even when no schema changes |

### From the command line

After unpacking a newer release or pulling new code, run:

```bash
php cli.php cmd=core-install
```

It creates the missing tables, then applies the pending updates, then republishes the stale bundles. See [[Installation|v2-Installation#running-core-install-on-an-installed-system]].

`cmd=core-update-schema` applies or rolls back one update with `apply=` or `rollback=`. With no argument it applies every pending update in order, then republishes every tracking bundle that is not current. It prints "Updates applied." or "There are no modules with pending updates to apply." When an update needs a decision first, it stops with "Updates paused: one needs …"; do what it says and run it again.

| Command | Does |
|---|---|
| `cmd=core-update-schema --listpending` | Lists the modules with pending updates, and applies nothing |
| `cmd=core-update-schema apply=<module>.<sequence>` | Applies one update, such as `apply=base.86` |
| `cmd=core-update-schema rollback=<module>.<sequence>` | Rolls one update back |

See [[Command Line Interface|v2-Command-Line-Interface]].

### From the browser

Any admin screen opens **Open Web Analytics Updater** while an update is pending. It lists **Modules with updates to apply**. **Apply updates** applies them and returns you to the settings with "Updates applied."

From the browser, the bundles are not published in the request. One `publish-trackers` job is queued instead, and the scheduler runs it within a minute.

An update that cannot run over the web stops with "Apply these updates from the command line: `php cli.php cmd=core-update-schema`". A second **Apply updates** while one is running is told "Another request is applying them. Reload this page in a few minutes."

### What a pending update stops

| | Schema update pending | Only a new tracker build pending |
|---|---|---|
| Admin and report screens | Open the updater | Open the updater |
| CLI commands | Refused: "Cannot perform action. OWA Updates required." | Run |
| REST API | Refused | Answers |
| Scheduled jobs | None run but `core-update`: "Schema updates are pending: running only core-update. Apply them with cmd=core-update-schema." | Run |
| Tracking (`log.php`) | Queued, and ingested once the updates are applied | Not stopped |

`cmd=core-update-schema` itself, and the updater, run in every case.

While an automatic update is being installed, `cmd=core-update-schema` is refused: "An automatic update is being installed; it runs the schema updates itself. Try again once it has finished."

## Publishing the tracking bundles

```bash
php cli.php cmd=publish-trackers
```

Writes every bundle that is not current: missing, or made from other settings or another tracker build. `force=1` rewrites every bundle; `site=<id>` publishes one Profile's. Run it after a change that `cmd=core-update-schema` and the settings screens do not see, such as a new `OWA_PUBLIC_URL`, `OWA_TRACKING_URL`, `OWA_ASSETS_URL` or `OWA_DEBUG`. See [[Tracking Tag|v2-Tracking-Tag#how-bundles-are-published]].

## After updating

```bash
php cli.php cmd=instance-info
php cli.php cmd=schedule-status
```

`instance-info` reports the versions, the schema, the scheduler, data freshness and the tracking queue in one pass. The **System health** screen shows the same, with the state of every Profile's bundle.

## Changes from 1.x

To move a 1.x installation to 2.0, see [[Upgrading from 1.x|Upgrading-from-1.x]].
