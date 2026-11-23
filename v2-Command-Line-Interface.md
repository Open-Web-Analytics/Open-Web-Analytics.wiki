> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Command Line Interface (CLI)|Command-Line-Interface-(CLI)]].

`cli.php` runs OWA's administration commands from a shell. Run it as the user that owns the installation's files, so that what a command writes stays writable by the web server and the scheduler.

## How a command runs

- **Only from a shell.** Requested over HTTP, `cli.php` answers 404.
- **As an administrator.** A command runs with the `admin` role. A command that lists a capability below refuses when the `admin` role lacks it, which happens only if the `capabilities` setting has been changed.
- **Not while schema updates are pending.** On a server with a database, every command except `core-update-schema` and `install` answers `Cannot perform action. OWA Updates required.` until `php cli.php cmd=core-update-schema` has run.
- **Only on its server roles.** Each command below lists the [[server roles|v2-Server-Roles]] it runs on. On any other it is refused and exits 1. `server-check` and `instance-info` run on every role.
- **Not when the endpoint is off.** `cli.php` does nothing when `disableAllEndpoints` is true or `disabledEndpoints` lists `cli.php`. See [[Settings|v2-Settings]].

An argument is written `name=value` or `--name=value`. A switch is written `--name`.

A command takes only the arguments its reference below lists. Given any other, it does nothing, names the argument, and exits 2.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | The command did what it was asked, or declined on purpose and said why. |
| 1 | The command failed, this server's role does not run it, or schema updates are pending. |
| 2 | The command line is wrong: no `cmd=`, a command that does not exist, an argument the command does not take, or a value it cannot read. |

## Commands you will use most

| Task | Command |
|---|---|
| The cron entry: run the scheduled jobs that are due | `php cli.php cmd=schedule-run`, every minute |
| Apply schema updates after deploying new code | `php cli.php cmd=core-update-schema` |
| Check the whole installation | `php cli.php cmd=instance-info` |
| Find out why a scheduled job is behind | `php cli.php cmd=schedule-status` |
| Rebuild reports for a range of days | `php cli.php cmd=cube-rebuild from=<yyyymmdd>` |
| Make an application password for a script | `php cli.php cmd=app-password-create user=<user id> name=<name>` |

## Command reference

> The reference below is generated from the code. To change it, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: cli -->

Run every command from the installation directory:

```bash
php cli.php cmd=<command> [argument=value ...] [--switch ...]
```

A switch can also be written `switch=1`.

- [`activate`](#activate) — Installs and activates a module.
- [`add-site`](#add-site) — Adds a tracked website or app as a Profile, under an existing Property or a new one.
- [`app-password-create`](#app-password-create) — Makes an application password for a user and prints it.
- [`app-password-list`](#app-password-list) — Lists a user's application passwords, with the id app-password-revoke takes.
- [`app-password-revoke`](#app-password-revoke) — Revokes a user's application password, or all of them.
- [`backup`](#backup) — Writes the tables this version of OWA uses to a gzipped SQL file, mode 0600, for restoring outside OWA.
- [`change-password`](#change-password) — Sets a user's password.
- [`core-update-check`](#core-update-check) — Stores new OWA releases as notifications, then finds the release this installation updates to automatically, downloads and verifies it, checks that it can be installed here, and stages it for the installer.
- [`core-update-ignore-window`](#core-update-ignore-window) — Makes the staged release install at the next scheduler run, within a minute, whatever its update window.
- [`core-update-install`](#core-update-install) — Installs the staged release now, whether cmd=core-update-stage or the release check staged it, whatever the automatic update settings say: backs up and copies its files, then runs its schema updates and republishes the tracking bundles.
- [`core-update-schema`](#core-update-schema) — Applies pending schema updates for every module, in order.
- [`core-update-stage`](#core-update-stage) — Downloads one release in place of the staged one, checks its SHA-256 and its signature, and checks it can be installed here, whatever the automatic update settings say.
- [`core-update-status`](#core-update-status) — Shows what automatic updates will do: the settings in effect, the staged release, whether and when it installs, its checks, and an unfinished install.
- [`core-update-unstage`](#core-update-unstage) — Deletes the staged release, so nothing installs until one is staged again: the next release check stages it again unless automatic updates are off.
- [`cube-rebuild`](#cube-rebuild) — Rebuilds the reporting cubes from the raw event table, one partition at a time.
- [`custom-dimension-apply`](#custom-dimension-apply) — Adds the columns of newly registered custom dimensions to the reporting cubes.
- [`custom-dimension-deregister`](#custom-dimension-deregister) — Removes a custom dimension from a Property, and drops its cube column with the values in it.
- [`custom-dimension-list`](#custom-dimension-list) — Lists registered custom dimensions and how many more each Property has room for.
- [`custom-dimension-register`](#custom-dimension-register) — Registers a collected key as a custom dimension, adding a column to the Property's reporting cube.
- [`deactivate`](#deactivate) — Deactivates a module.
- [`drain-tracker-ingest`](#drain-tracker-ingest) — Ingests the beacons waiting in the tracker-ingest queue, until it is empty or the time budget runs out.
- [`geoip-update-db`](#geoip-update-db) — Downloads the MaxMind GeoLite2 database that IP lookups resolve against.
- [`install`](#install) — Installs OWA: applies the database schema, creates the admin user and adds the first tracked website.
- [`install-module`](#install-module) — Deprecated: does the same as activate.
- [`instance-info`](#instance-info) — Prints one read-only report on the whole installation: versions, scheduler, retention, partitions and the other things that fail without an error.
- [`jobs`](#jobs) — Lists the one-off job queue.
- [`jobs-forget`](#jobs-forget) — Deletes one job from the one-off job queue.
- [`jobs-prune`](#jobs-prune) — Deletes finished one-off jobs: done ones after 7 days, failed ones after 30.
- [`jobs-retry`](#jobs-retry) — Makes a failed one-off job due now, with its attempts cleared.
- [`partition-drop`](#partition-drop) — Drops partitions holding only data older than a cutoff.
- [`partition-reorganize`](#partition-reorganize) — Changes the partition granularity of the event tables, one month at a time.
- [`partition-rotate`](#partition-rotate) — Adds the partitions ahead, merges old periods, and drops what the retention settings say not to keep.
- [`partition-status`](#partition-status) — Reports how each partitioned table is laid out: what it covers, at what granularity, how much of the partition ceiling it uses, what is in the catch-all and how long the lead lasts.
- [`prune-event-queue-archives`](#prune-event-queue-archives) — Deletes archived files of the file-based event queues.
- [`publish-trackers`](#publish-trackers) — Publishes the Profiles' tracking bundles that are not current.
- [`reset-secrets`](#reset-secrets) — Replaces OWA_NONCE_KEY, OWA_NONCE_SALT, OWA_AUTH_KEY and OWA_AUTH_SALT in owa-config.php with new random values.
- [`schedule-run`](#schedule-run) — Runs every scheduled job that is due.
- [`schedule-status`](#schedule-status) — Reports what the scheduler is doing and, for a job that is behind, the first cause that explains it.
- [`server-check`](#server-check) — Prints this server's role, what it serves, the tracking queue backend and anything owa-config.php is missing for the role.
- [`strings-extract`](#strings-extract) — Writes the English string catalogue, conf/strings/en.php, from the CoreAPI::t() and CoreAPI::tn() calls in the code and the OWA.l() and OWA.ln() calls in the reporting JavaScript.
- [`tables-cleanup`](#tables-cleanup) — Reports the tables under OWA's prefix that this version does not use, such as a retired 1.x table or a removed module's; with --drop, drops them.
- [`tracker-ingest-provision`](#tracker-ingest-provision) — Creates the tracker-ingest queue and its dead-letter queue, or confirms they exist.
- [`tracker-ingest-replay`](#tracker-ingest-replay) — Sends the tracker-ingest dead letters that decode back to the intake, and deletes those older than raw_retention_months.
- [`ua-update-definitions`](#ua-update-definitions) — Downloads the latest user-agent patterns OWA identifies browsers and crawlers with, into owa-data/ua-parser/.
- [`v1-drop`](#v1-drop) — Reports the 1.x tracking tables and what they hold; with --drop, drops them.
- [`version-info`](#version-info) — Prints what this code is as JSON: its version, what it needs of a server, each module's schema and every schema update, with whether its rollback restores what it changed.

### activate

Installs and activates a module.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`, `console`.

| Argument | Description |
|---|---|
| `module=<name>` | Required. The module's name. |

### add-site

Adds a tracked website or app as a Profile, under an existing Property or a new one.

Requires the `edit_sites` capability.

Runs on server roles: `full`, `worker`, `console`.

| Argument | Description |
|---|---|
| `domain=<url>` | Required for a website. Its domain. |
| `name=<text>` | Required unless propertyId= is given. Names the new Property. |
| `propertyId=<id>` | Add the Profile to this existing Property instead of creating one. |
| `streamType=<web\|app>` | What the Profile observes. Defaults to web. |
| `appId=<id>` | Required for an app. Its bundle ID or package name. |
| `description=<text>` | A description. |
| `site_family=<text>` | A family name to group it under. |

### app-password-create

Makes an application password for a user and prints it. It is shown once and cannot be retrieved later.

Requires the `edit_users` capability.

Runs on server roles: `full`, `worker`, `console`.

| Argument | Description |
|---|---|
| `user=<user id>` | Required. The user the password authenticates as. |
| `name=<name>` | Required. What will use it, so it can be told apart from the user's others. |
| `scope=read\|full` | read allows GET and HEAD requests only; full allows everything the user's role can do. Defaults to read. |

### app-password-list

Lists a user's application passwords, with the id app-password-revoke takes.

Requires the `edit_users` capability.

Runs on server roles: `full`, `worker`, `console`.

| Argument | Description |
|---|---|
| `user=<user id>` | Required. The user whose passwords to list. |

### app-password-revoke

Revokes a user's application password, or all of them. Anything using one stops working immediately.

Requires the `edit_users` capability.

Runs on server roles: `full`, `worker`, `console`.

| Argument | Description |
|---|---|
| `user=<user id>` | Required. The user the password belongs to. |
| `id=<id>` | The password's id, from app-password-list. Required unless --all is given. |
| `--all` | Revoke every application password the user has. |

### backup

Writes the tables this version of OWA uses to a gzipped SQL file, mode 0600, for restoring outside OWA. The cubes are never included (cmd=cube-rebuild rebuilds them), nor are old tables nothing uses (cmd=tables-cleanup). Refused before the 1.x migration has run.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `scope=<application\|data\|all>` | The tables this version uses, as each module's entities declare them. application: configuration, users, Properties, goals, settings, notices, jobs. data: the tables tracking writes. all: both. |
| `dir=<path>` | The directory to write to, outside the web root. Defaults to OWA_BACKUP_DIR. |

### change-password

Sets a user's password.

Requires the `edit_settings` capability.

Runs on server roles: `full`, `worker`, `console`.

| Argument | Description |
|---|---|
| `user=<user id>` | Required. The user name of the account. |
| `password=<password>` | Required. The new password, at least 6 characters. |

### core-update-check

Stores new OWA releases as notifications, then finds the release this installation updates to automatically, downloads and verifies it, checks that it can be installed here, and stages it for the installer. Installs nothing. Runs on the scheduler every six hours as core-update-check.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `--dry-run` | Only say which release that is: nothing is downloaded or written. |

### core-update-ignore-window

Makes the staged release install at the next scheduler run, within a minute, whatever its update window. Only a release that installs itself; one staged by hand is installed with cmd=core-update-install.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

```bash
php cli.php cmd=core-update-ignore-window
```

Takes no arguments.

### core-update-install

Installs the staged release now, whether cmd=core-update-stage or the release check staged it, whatever the automatic update settings say: backs up and copies its files, then runs its schema updates and republishes the tracking bundles. A failing install starts over with fresh attempts.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `--force` | Install it even when it is not newer than the installed release (going back, or the same release again). Only the files change: a release older than the database schema is not staged, and cmd=core-update-stage lists the rollbacks to run first. |

### core-update-schema

Applies pending schema updates for every module, in order. When an update needs a choice from the operator, it stops and says what to run.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `--listpending` | List the modules with pending updates, and apply nothing. |
| `apply=<module>.<sequence>` | Apply one update. |
| `rollback=<module>.<sequence>` | Roll back one update. |
| `--force` | With apply=: apply out of sequence. |
| `since=<cutoff>` | For the 1.x history migration: migrate events newer than a date (yyyymmdd) or a period such as 2years. |
| `--all` | For the 1.x history migration: migrate everything. |

### core-update-stage

Downloads one release in place of the staged one, checks its SHA-256 and its signature, and checks it can be installed here, whatever the automatic update settings say. It is not scheduled: install it with cmd=core-update-install. The release check leaves it alone for 24 hours. For an older release, prints the rollback commands to run first.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `version=<x.y.z>` | The release to stage, in this major version. |

### core-update-status

Shows what automatic updates will do: the settings in effect, the staged release, whether and when it installs, its checks, and an unfinished install.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

```bash
php cli.php cmd=core-update-status
```

Takes no arguments.

### core-update-unstage

Deletes the staged release, so nothing installs until one is staged again: the next release check stages it again unless automatic updates are off. Refused while an install runs or is unfinished.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `version=<x.y.z>` | Only if it is the release staged. |

### cube-rebuild

Rebuilds the reporting cubes from the raw event table, one partition at a time. With no property=, covers every existing cube and every Property with raw events in the range, creating a cube on a Property's first data. Dates select partitions, so a range is widened to the whole partitions it touches.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `from=<yyyymmdd>` | First date to rebuild. With no to=, the range runs through today. With no dates at all, the range is yesterday and today, and a cube that is behind is caught up from its oldest unsettled partition. |
| `to=<yyyymmdd>` | Last date to rebuild, inclusive. With no from=, the range starts today. |
| `days=<n>` | The last n days, today included. n must be 1 or more. Ignored when from= or to= is given. |
| `property=<id>` | Rebuild only this Property's cube, whether or not it has collected anything in the range. |
| `--dry-run` | Print each partition's build statement, and change nothing. Says whether a missing cube would be created. |
| `steps=1` | After each partition, print the time and row count of every build step. |

### custom-dimension-apply

Adds the columns of newly registered custom dimensions to the reporting cubes. Runs on the scheduler as apply-custom-dimensions.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `property=<id>` | Bring only this Property's cube into line with its registrations, dropping the columns of removed dimensions as well as adding new ones. Without it, only cubes with a registration pending or failed are changed, so a cube whose only change is a removal waits for its next build. |

### custom-dimension-deregister

Removes a custom dimension from a Property, and drops its cube column with the values in it. The collected values stay in the raw events, so registering again and rebuilding brings them back.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `property=<id>` | Required. The Property. |
| `key=<key>` | Required. The collected key to stop reporting on. |
| `--defer` | Remove the registration now and leave the column drop to the next build or apply job. |

### custom-dimension-list

Lists registered custom dimensions and how many more each Property has room for.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `property=<id>` | List only this Property's. Defaults to every Property that has one. |

### custom-dimension-register

Registers a collected key as a custom dimension, adding a column to the Property's reporting cube. Existing rows are not backfilled; rebuild the range with cube-rebuild to fill them.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `property=<id>` | Required. The Property. |
| `key=<key>[,<key>...]` | Required. The collected key, or several separated by commas, which are added in one table rebuild. |
| `scope=<event\|user>` | Required. event reads the value from each event; user reads it from the visitor store. |
| `type=<string\|integer\|decimal>` | The column type. Defaults to string. |
| `label=<text>` | The name shown in reports. Only with a single key. |
| `--defer` | Record the registration and leave the column to the next build or apply job. |
| `--dry-run` | Report what would be registered, and change nothing. |

### deactivate

Deactivates a module.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`, `console`.

| Argument | Description |
|---|---|
| `module=<name>` | Required. The module's name. |

### drain-tracker-ingest

Ingests the beacons waiting in the tracker-ingest queue, until it is empty or the time budget runs out. First forwards any beacons the queue refused and the file queue kept. Runs on the scheduler every minute.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`, `collector`.

| Argument | Description |
|---|---|
| `seconds=<n>` | Time budget in seconds. Defaults to 45. |
| `forward_only=1` | Only forward the beacons the file queue kept to the tracker-ingest queue, without ingesting. For a collector, from cron. |
| `scheduled=1` | Set by the scheduler. A scheduled run reports only when it did something. |

### geoip-update-db

Downloads the MaxMind GeoLite2 database that IP lookups resolve against. Needs a MaxMind licence key.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

Available while the `maxmind_geoip` module is active.

| Argument | Description |
|---|---|
| `license-key=<key>` | The licence key. Defaults to the module's db_license_key, then ws_license_key, setting. |
| `edition=<name>` | The edition to download: GeoLite2-City, GeoLite2-Country. Defaults to the one the module reads. |
| `--force` | Download even when the local copy is as new as MaxMind's. |
| `--dry-run` | Report what would be downloaded, and write nothing. |
| `scheduled=1` | Set by the scheduler. Skips quietly without a licence key, counts an already current copy as success, never downloads when MaxMind's update check fails while a local copy exists, and waits a day after a download that did not install. |

### install

Installs OWA: applies the database schema, creates the admin user and adds the first tracked website. owa-config.php must exist first.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `user_id=<name>` | Required. The admin account's user name. |
| `password=<password>` | Required. The admin account's password, at least 6 characters. |
| `email_address=<email>` | Required. The admin account's email address, used for password recovery. |
| `domain=<url>` | Required. The domain of the first website to track. |
| `description=<text>` | A description of the first website. |
| `site_family=<text>` | A family name to group the first website under. |

### install-module

Deprecated: does the same as activate.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `module=<name>` | Required. The module's name. |

### instance-info

Prints one read-only report on the whole installation: versions, scheduler, retention, partitions and the other things that fail without an error. Exits 0 whatever it finds unless strict=1.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `collector`, `worker`, `console`, `api`.

| Argument | Description |
|---|---|
| `strict=1` | Exit non-zero when anything is in a FAIL state, for monitoring. |
| `no-color=1` | Plain output with no colour. Also off when NO_COLOR is set. |

### jobs

Lists the one-off job queue.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `status=<pending\|running\|failed\|done>` | List only jobs in this state. |
| `limit=<n>` | How many to list. Defaults to 50. |

### jobs-forget

Deletes one job from the one-off job queue.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `id=<id>` | Required. The job to delete. |

### jobs-prune

Deletes finished one-off jobs: done ones after 7 days, failed ones after 30. Runs on the scheduler as prune-job-queue.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

```bash
php cli.php cmd=jobs-prune
```

Takes no arguments.

### jobs-retry

Makes a failed one-off job due now, with its attempts cleared.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `id=<id\|all>` | Required. The job to retry, or all for every failed job. |

### partition-drop

Drops partitions holding only data older than a cutoff. A partition that straddles the cutoff is kept, and the command reports the date before which data no longer exists. Not bound by the retention settings.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `older-than=<cutoff>` | Required. A date (yyyymmdd) or a period back from today, such as 12months, 18m or 2years. |
| `only=<raw\|cubes>` | Drop from the raw event tables only, or from every reporting cube only. |
| `property=<id>` | Drop only from this Property's cube. |
| `table=<name>` | Drop only from this table. |
| `--force` | Proceed when every historical partition of a table would be dropped. |
| `--dry-run` | Report what would be dropped, and change nothing. |

### partition-reorganize

Changes the partition granularity of the event tables, one month at a time. On a reporting cube the daily front is left to partition-rotate.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `granularity=<monthly\|half-month\|quarter-month>` | Required. The new partition size. daily is refused for a cube. |
| `from=<yyyymmdd>` | Reorganize from this date. |
| `to=<yyyymmdd>` | Reorganize up to this date. |
| `table=<name>` | Reorganize only this table. |
| `--force` | Proceed when the result needs more partitions than the ceiling allows. |
| `--dry-run` | Report the plan, and change nothing. |

### partition-rotate

Adds the partitions ahead, merges old periods, and drops what the retention settings say not to keep. Runs on the scheduler daily as rotate-partitions. How much is kept comes from the retention settings, not from an argument.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `months-ahead=<n>` | How many months of future partitions to keep. Defaults to 12. |
| `granularity=<monthly\|half-month\|quarter-month>` | Granularity for new lead partitions. Defaults to what each table is on. |
| `table=<name>` | Rotate only this table. |
| `--force` | Proceed when a table would go over the partition ceiling. |
| `--dry-run` | Report what a run would do now, and change nothing. |
| `raw-months=<n>` | With --dry-run: what keeping n months of raw events would do. |
| `cube-months=<n>` | With --dry-run: what keeping n months in the cubes would do. |
| `property=<id>` | With --dry-run and cube-months=: try the window on this Property's cube. |

### partition-status

Reports how each partitioned table is laid out: what it covers, at what granularity, how much of the partition ceiling it uses, what is in the catch-all and how long the lead lasts. Read-only.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `table=<name>` | Report only this table. |

### prune-event-queue-archives

Deletes archived files of the file-based event queues.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `queues=<name>[,<name>...]` | The queues to prune. Defaults to every registered queue. |
| `interval=<seconds>` | Age beyond which an archive is deleted. Defaults to 86400. |
| `scheduled=1` | Set by the scheduler. Deletes only archives older than raw_retention_months, and none when it is not set; interval= is ignored. |

### publish-trackers

Publishes the Profiles' tracking bundles that are not current. Saves and cmd=core-update-schema publish on their own; run it after a change neither sees, such as a config-file constant.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `force=1` | Publish every bundle, current or not. |
| `site=<id>` | Publish only this Profile's bundle. |

### reset-secrets

Replaces OWA_NONCE_KEY, OWA_NONCE_SALT, OWA_AUTH_KEY and OWA_AUTH_SALT in owa-config.php with new random values. Every application password stops working, as do signed-in sessions.

Requires the `edit_settings` capability.

Runs on server roles: `full`, `worker`.

```bash
php cli.php cmd=reset-secrets
```

Takes no arguments.

### schedule-run

Runs every scheduled job that is due. The one command that belongs in cron, every minute.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `--dry-run` | Report what would run, and change nothing. |
| `job=<name>` | With --force or --force-release: the job to act on. |
| `--force` | With job=: run the job now, whatever its schedule. |
| `--force-release` | With job=: drop a lock left by a process that died. |
| `--prune-orphans` | Forget the state of jobs that are no longer registered. |

### schedule-status

Reports what the scheduler is doing and, for a job that is behind, the first cause that explains it. Read-only.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`, `console`.

| Argument | Description |
|---|---|
| `format=markdown` | Print the registered jobs as a Markdown table instead. |

### server-check

Prints this server's role, what it serves, the tracking queue backend and anything owa-config.php is missing for the role. On a collector, sends a test message to the queue and receives and deletes it, and with OWA_TRACKING_URL set requests its own log.php through it. Exits 1 when something is missing or a test fails.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `collector`, `worker`, `console`, `api`.

```bash
php cli.php cmd=server-check
```

Takes no arguments.

### strings-extract

Writes the English string catalogue, conf/strings/en.php, from the CoreAPI::t() and CoreAPI::tn() calls in the code and the OWA.l() and OWA.ln() calls in the reporting JavaScript. Also writes conf/strings/script-keys.php, the keys the JavaScript uses, and reports calls whose text is not a literal.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `check=1` | Report whether the catalogue and the key list are current, and write nothing. |

### tables-cleanup

Reports the tables under OWA's prefix that this version does not use, such as a retired 1.x table or a removed module's; with --drop, drops them. Leaves the cubes, and the 1.x tracking tables to cmd=v1-drop. Refused while updates are pending.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `--drop` | Drop the tables. |

### tracker-ingest-provision

Creates the tracker-ingest queue and its dead-letter queue, or confirms they exist.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

```bash
php cli.php cmd=tracker-ingest-provision
```

Takes no arguments.

### tracker-ingest-replay

Sends the tracker-ingest dead letters that decode back to the intake, and deletes those older than raw_retention_months. Runs on the scheduler daily as replay-tracker-ingest.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `scheduled=1` | Set by the scheduler. Replays only dead letters not replayed before. |

### ua-update-definitions

Downloads the latest user-agent patterns OWA identifies browsers and crawlers with, into owa-data/ua-parser/.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `--dry-run` | Report what would be downloaded, and write nothing. |

### v1-drop

Reports the 1.x tracking tables and what they hold; with --drop, drops them. Refused until the 1.x history migration has run.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `--drop` | Drop the tables. |

### version-info

Prints what this code is as JSON: its version, what it needs of a server, each module's schema and every schema update, with whether its rollback restores what it changed. Runs without OWA booted.

Runs on server roles: `full`, `worker`.

| Argument | Description |
|---|---|
| `--file=<path>` | Write the JSON to this file instead of printing it. The build writes release.json. |

<!-- END GENERATED: cli -->
