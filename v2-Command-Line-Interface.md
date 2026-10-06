> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Command Line Interface (CLI)|Command-Line-Interface-(CLI)]].

OWA's administration commands run through `cli.php` in the installation directory. Run them as the user that owns the installation's files. A command with a **Capability** refuses unless the CLI user has it.

> The tables below are generated from the code. To change one, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: cli -->

Run every command from the installation directory:

```bash
php cli.php cmd=<command> [argument=value ...] [--switch ...]
```

A switch can also be written `switch=1`.

| Command | What it does | Capability | Module |
|---|---|---|---|
| [`activate`](#activate) | Installs and activates a module. | `edit_modules` | base |
| [`add-site`](#add-site) | Adds a tracked website or app as a Profile, under an existing Property or a new one. | `edit_sites` | base |
| [`change-password`](#change-password) | Sets a user's password. | `edit_settings` | base |
| [`cube-rebuild`](#cube-rebuild) | Rebuilds the reporting cubes from the raw event table, one partition at a time. | `edit_modules` | base |
| [`custom-dimension-apply`](#custom-dimension-apply) | Adds the columns of newly registered custom dimensions to the reporting cubes, and drops those of deregistered ones. | `edit_modules` | base |
| [`custom-dimension-deregister`](#custom-dimension-deregister) | Removes a custom dimension from a Property, and drops its cube column with the values in it. | `edit_modules` | base |
| [`custom-dimension-list`](#custom-dimension-list) | Lists registered custom dimensions and how many more each Property has room for. | `edit_modules` | base |
| [`custom-dimension-register`](#custom-dimension-register) | Registers a collected key as a custom dimension, adding a column to the Property's reporting cube. | `edit_modules` | base |
| [`deactivate`](#deactivate) | Deactivates a module. | `edit_modules` | base |
| [`drain-tracker-ingest`](#drain-tracker-ingest) | Ingests the beacons waiting in the tracker-ingest queue, until it is empty or the time budget runs out. | `edit_modules` | base |
| [`fetch-notifications`](#fetch-notifications) | Fetches OWA's release announcements and stores the new ones as notifications. | — | base |
| [`flush-cache`](#flush-cache) | Empties OWA's object cache. | — | base |
| [`install`](#install) | Installs OWA: applies the database schema, creates the admin user and adds the first tracked website. | — | base |
| [`install-module`](#install-module) | Deprecated: does the same as activate. | `edit_modules` | base |
| [`instance-info`](#instance-info) | Prints one read-only report on the whole installation: versions, scheduler, retention, partitions and the other things that fail without an error. | `edit_modules` | base |
| [`jobs`](#jobs) | Lists the one-off job queue. | `edit_modules` | base |
| [`jobs-forget`](#jobs-forget) | Deletes one job from the one-off job queue. | `edit_modules` | base |
| [`jobs-prune`](#jobs-prune) | Deletes finished one-off jobs: done ones after 7 days, failed ones after 30. | `edit_modules` | base |
| [`jobs-retry`](#jobs-retry) | Makes a failed one-off job due now, with its attempts cleared. | `edit_modules` | base |
| [`partition-drop`](#partition-drop) | Drops partitions holding only data older than a cutoff. | `edit_modules` | base |
| [`partition-init`](#partition-init) | Partitions the event tables of an installation that predates partitioning, with a lead of future partitions. | `edit_modules` | base |
| [`partition-reorganize`](#partition-reorganize) | Changes the partition granularity of the event tables, one month at a time. | `edit_modules` | base |
| [`partition-rotate`](#partition-rotate) | Adds the partitions ahead, merges old periods, and drops what the retention settings say not to keep. | `edit_modules` | base |
| [`partition-status`](#partition-status) | Reports how each partitioned table is laid out: what it covers, at what granularity, how much of the partition ceiling it uses, what is in the catch-all and how long the lead lasts. | `edit_modules` | base |
| [`prune-event-queue-archives`](#prune-event-queue-archives) | Deletes archived files of the file-based event queues. | `edit_modules` | base |
| [`publish-trackers`](#publish-trackers) | Publishes the Profiles' tracking bundles that are not current. | — | base |
| [`reset-secrets`](#reset-secrets) | Replaces OWA_NONCE_KEY, OWA_NONCE_SALT, OWA_AUTH_KEY and OWA_AUTH_SALT in owa-config.php with new random values. | `edit_settings` | base |
| [`schedule-run`](#schedule-run) | Runs every scheduled job that is due. | `edit_modules` | base |
| [`schedule-status`](#schedule-status) | Reports what the scheduler is doing and, for a job that is behind, the first cause that explains it. | `edit_modules` | base |
| [`strings-extract`](#strings-extract) | Writes the English string catalogue, conf/strings/en.php, from the CoreAPI::t() calls in the code, and reports calls whose text is not a literal. | — | base |
| [`tracker-ingest-provision`](#tracker-ingest-provision) | Creates the tracker-ingest queue and its dead-letter queue, or confirms they exist. | `edit_modules` | base |
| [`tracker-ingest-replay`](#tracker-ingest-replay) | Sends the tracker-ingest dead letters that decode back to the intake. | `edit_modules` | base |
| [`update`](#update) | Applies pending schema updates for every module, in order. | — | base |
| [`update-geoip-db`](#update-geoip-db) | Downloads the MaxMind GeoLite2 database that IP lookups resolve against. | `edit_modules` | maxmind_geoip |
| [`update-ua-regexes`](#update-ua-regexes) | Downloads the latest user-agent patterns OWA identifies browsers and crawlers with, into owa-data/ua-parser/. | `edit_modules` | base |
| [`v1-drop`](#v1-drop) | Reports the 1.x tracking tables and what they hold; with --drop, drops them. | `edit_modules` | base |

### activate

Installs and activates a module.

| Argument | Description |
|---|---|
| `module=<name>` | Required. The module's name. |

### add-site

Adds a tracked website or app as a Profile, under an existing Property or a new one.

| Argument | Description |
|---|---|
| `domain=<url>` | Required for a website. Its domain. |
| `name=<text>` | Required unless propertyId= is given. Names the new Property. |
| `propertyId=<id>` | Add the Profile to this existing Property instead of creating one. |
| `streamType=<web\|app>` | What the Profile observes. Defaults to web. |
| `appId=<id>` | Required for an app. Its bundle ID or package name. |
| `description=<text>` | A description. |
| `site_family=<text>` | A family name to group it under. |

### change-password

Sets a user's password.

| Argument | Description |
|---|---|
| `user=<user id>` | Required. The user name of the account. |
| `password=<password>` | Required. The new password, at least 6 characters. |

### cube-rebuild

Rebuilds the reporting cubes from the raw event table, one partition at a time. With no property=, covers every existing cube and every Property with raw events in the range, creating a cube on a Property's first data. Dates select partitions, so a range is widened to the whole partitions it touches.

| Argument | Description |
|---|---|
| `from=<yyyymmdd>` | First date to rebuild. Defaults to yesterday. |
| `to=<yyyymmdd>` | Last date to rebuild. Defaults to today. |
| `days=<n>` | The last n days, today included. Instead of from= and to=. |
| `property=<id>` | Rebuild only this Property's cube. |
| `--dry-run` | Print the statements a build would run, and run nothing. |
| `steps=1` | Print per-step timings and counts. |

### custom-dimension-apply

Adds the columns of newly registered custom dimensions to the reporting cubes, and drops those of deregistered ones. Runs on the scheduler as apply-custom-dimensions.

| Argument | Description |
|---|---|
| `property=<id>` | Apply only this Property's. Defaults to every cube with something pending. |

### custom-dimension-deregister

Removes a custom dimension from a Property, and drops its cube column with the values in it. The collected values stay in the raw events, so registering again and rebuilding brings them back.

| Argument | Description |
|---|---|
| `property=<id>` | Required. The Property. |
| `key=<key>` | Required. The collected key to stop reporting on. |
| `--defer` | Remove the registration now and leave the column drop to the next build or apply job. |

### custom-dimension-list

Lists registered custom dimensions and how many more each Property has room for.

| Argument | Description |
|---|---|
| `property=<id>` | List only this Property's. Defaults to every Property that has one. |

### custom-dimension-register

Registers a collected key as a custom dimension, adding a column to the Property's reporting cube. Existing rows are not backfilled; rebuild the range with cube-rebuild to fill them.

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

| Argument | Description |
|---|---|
| `module=<name>` | Required. The module's name. |

### drain-tracker-ingest

Ingests the beacons waiting in the tracker-ingest queue, until it is empty or the time budget runs out. Runs on the scheduler every minute.

| Argument | Description |
|---|---|
| `seconds=<n>` | Time budget in seconds. Defaults to 45. |
| `scheduled=1` | Set by the scheduler. A scheduled run refuses when tracker_ingest_drain is external. |

### fetch-notifications

Fetches OWA's release announcements and stores the new ones as notifications. Runs on the scheduler daily as fetch-notifications.

```bash
php cli.php cmd=fetch-notifications
```

Takes no arguments.

### flush-cache

Empties OWA's object cache.

```bash
php cli.php cmd=flush-cache
```

Takes no arguments.

### install

Installs OWA: applies the database schema, creates the admin user and adds the first tracked website. owa-config.php must exist first. The admin user's password is set to the database password from owa-config.php.

| Argument | Description |
|---|---|
| `user_id=<name>` | Required. The admin account's user name. |
| `email_address=<email>` | Required. The admin account's email address, used for password recovery. |
| `domain=<url>` | Required. The domain of the first website to track. |
| `description=<text>` | A description of the first website. |
| `site_family=<text>` | A family name to group the first website under. |

### install-module

Deprecated: does the same as activate.

| Argument | Description |
|---|---|
| `module=<name>` | Required. The module's name. |

### instance-info

Prints one read-only report on the whole installation: versions, scheduler, retention, partitions and the other things that fail without an error. Exits 0 whatever it finds unless strict=1.

| Argument | Description |
|---|---|
| `strict=1` | Exit non-zero when anything is in a FAIL state, for monitoring. |
| `no-color=1` | Plain output with no colour. Also off when NO_COLOR is set. |

### jobs

Lists the one-off job queue.

| Argument | Description |
|---|---|
| `status=<pending\|running\|failed\|done>` | List only jobs in this state. |
| `limit=<n>` | How many to list. Defaults to 50. |

### jobs-forget

Deletes one job from the one-off job queue.

| Argument | Description |
|---|---|
| `id=<id>` | Required. The job to delete. |

### jobs-prune

Deletes finished one-off jobs: done ones after 7 days, failed ones after 30. Runs on the scheduler as prune-job-queue.

```bash
php cli.php cmd=jobs-prune
```

Takes no arguments.

### jobs-retry

Makes a failed one-off job due now, with its attempts cleared.

| Argument | Description |
|---|---|
| `id=<id\|all>` | Required. The job to retry, or all for every failed job. |

### partition-drop

Drops partitions holding only data older than a cutoff. A partition that straddles the cutoff is kept, and the command reports the date before which data no longer exists. Not bound by the retention settings.

| Argument | Description |
|---|---|
| `older-than=<cutoff>` | Required. A date (yyyymmdd) or a period back from today, such as 12months, 18m or 2years. |
| `only=<raw\|cubes>` | Drop from the raw event tables only, or from every reporting cube only. |
| `property=<id>` | Drop only from this Property's cube. |
| `table=<name>` | Drop only from this table. |
| `--force` | Proceed when every historical partition of a table would be dropped. |
| `--dry-run` | Report what would be dropped, and change nothing. |

### partition-init

Partitions the event tables of an installation that predates partitioning, with a lead of future partitions. A table already partitioned is skipped. The first run rewrites every table it converts.

| Argument | Description |
|---|---|
| `granularity=<monthly\|half-month\|quarter-month>` | Partition size. Defaults to what each table is on, or monthly. |
| `months-ahead=<n>` | How many months of future partitions to keep. Defaults to 12. |
| `table=<name>` | Partition only this table. |
| `--force` | Proceed when the plan needs more partitions than the ceiling allows. |
| `--dry-run` | Report the plan, and change nothing. |

### partition-reorganize

Changes the partition granularity of the event tables, one month at a time. On a reporting cube the daily front is left to partition-rotate.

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

| Argument | Description |
|---|---|
| `months-ahead=<n>` | How many months of future partitions to keep. Defaults to 12. |
| `granularity=<monthly\|half-month\|quarter-month>` | Granularity for new lead partitions. Defaults to what each table is on. |
| `table=<name>` | Rotate only this table. |
| `--dry-run` | Report what a run would do now, and change nothing. |
| `raw-months=<n>` | With --dry-run: what keeping n months of raw events would do. |
| `cube-months=<n>` | With --dry-run: what keeping n months in the cubes would do. |
| `property=<id>` | With --dry-run and cube-months=: try the window on this Property's cube. |

### partition-status

Reports how each partitioned table is laid out: what it covers, at what granularity, how much of the partition ceiling it uses, what is in the catch-all and how long the lead lasts. Read-only.

| Argument | Description |
|---|---|
| `table=<name>` | Report only this table. |

### prune-event-queue-archives

Deletes archived files of the file-based event queues.

| Argument | Description |
|---|---|
| `queues=<name>[,<name>...]` | The queues to prune. Defaults to every registered queue. |
| `interval=<seconds>` | Age beyond which an archive is deleted. Defaults to 86400. |

### publish-trackers

Publishes the Profiles' tracking bundles that are not current. Saves and cmd=update publish on their own; run it after a change neither sees, such as a config-file constant.

| Argument | Description |
|---|---|
| `force=1` | Publish every bundle, current or not. |
| `site=<id>` | Publish only this Profile's bundle. |

### reset-secrets

Replaces OWA_NONCE_KEY, OWA_NONCE_SALT, OWA_AUTH_KEY and OWA_AUTH_SALT in owa-config.php with new random values.

```bash
php cli.php cmd=reset-secrets
```

Takes no arguments.

### schedule-run

Runs every scheduled job that is due. The one command that belongs in cron, every minute.

| Argument | Description |
|---|---|
| `--dry-run` | Report what would run, and change nothing. |
| `job=<name>` | With --force or --force-release: the job to act on. |
| `--force` | With job=: run the job now, whatever its schedule. |
| `--force-release` | With job=: drop a lock left by a process that died. |
| `--prune-orphans` | Forget the state of jobs that are no longer registered. |

### schedule-status

Reports what the scheduler is doing and, for a job that is behind, the first cause that explains it. Read-only.

| Argument | Description |
|---|---|
| `format=markdown` | Print the registered jobs as a Markdown table instead. |

### strings-extract

Writes the English string catalogue, conf/strings/en.php, from the CoreAPI::t() calls in the code, and reports calls whose text is not a literal.

| Argument | Description |
|---|---|
| `check=1` | Report whether the catalogue is current, and write nothing. |

### tracker-ingest-provision

Creates the tracker-ingest queue and its dead-letter queue, or confirms they exist.

```bash
php cli.php cmd=tracker-ingest-provision
```

Takes no arguments.

### tracker-ingest-replay

Sends the tracker-ingest dead letters that decode back to the intake. Runs on the scheduler daily as replay-tracker-ingest.

| Argument | Description |
|---|---|
| `scheduled=1` | Set by the scheduler. Replays only dead letters not replayed before. |

### update

Applies pending schema updates for every module, in order. When an update needs a choice from the operator, it stops and says what to run.

| Argument | Description |
|---|---|
| `listpending` | List the modules with pending updates, and apply nothing. |
| `apply=<module>.<sequence>` | Apply one update. |
| `rollback=<module>.<sequence>` | Roll back one update. |
| `--force` | With apply=: apply out of sequence. |
| `since=<cutoff>` | For the 1.x history migration: migrate events newer than a date (yyyymmdd) or a period such as 2years. |
| `--all` | For the 1.x history migration: migrate everything. |

### update-geoip-db

Downloads the MaxMind GeoLite2 database that IP lookups resolve against. Needs a MaxMind licence key.

Available while the `maxmind_geoip` module is active.

| Argument | Description |
|---|---|
| `license-key=<key>` | The licence key. Defaults to the module's db_license_key, then ws_license_key, setting. |
| `edition=<name>` | The edition to download: GeoLite2-City, GeoLite2-Country. Defaults to the one the module reads. |
| `--force` | Download even when the local copy is as new as MaxMind's. |
| `--dry-run` | Report what would be downloaded, and write nothing. |

### update-ua-regexes

Downloads the latest user-agent patterns OWA identifies browsers and crawlers with, into owa-data/ua-parser/.

| Argument | Description |
|---|---|
| `--dry-run` | Report what would be downloaded, and write nothing. |

### v1-drop

Reports the 1.x tracking tables and what they hold; with --drop, drops them. Refused until the 1.x history migration has run.

| Argument | Description |
|---|---|
| `--drop` | Drop the tables. |

<!-- END GENERATED: cli -->
