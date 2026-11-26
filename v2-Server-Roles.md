> **This is the documentation for OWA 2.0, which has not been released yet.** For the current release, see [[Home]].

One server doing everything is the default, and needs nothing set. To split an install across servers, give each one a role with `OWA_SERVER_ROLE` in its `owa-config.php`. The servers share the database, and collectors and workers share a queue.

## The roles

| Role | Serves | Scheduler | Database | Needs in `owa-config.php` |
|---|---|---|---|---|
| `full` (the default) | `log.php`, the admin and report screens (`index.php`), the REST API (`api/`), the CLI, the installer | yes | yes | The database settings, the four keys and salts, `OWA_PUBLIC_URL` |
| `collector` | `log.php`, and the CLI commands marked for it | no | **no** | `OWA_SERVER_ROLE` and a queue other than the file queue, such as `OWA_SQS_QUEUE_URL` |
| `worker` | The CLI, every command | yes | yes | As `full`, and the collectors' `OWA_SQS_QUEUE_URL` |
| `console` | The admin and report screens, and the CLI commands marked for it | no | yes | As `full` |
| `api` | The REST API, and the CLI commands marked for it | no | yes | As `full` |

A comma list combines roles, such as `console,api`. `full` in a list is all of them.

`cmd=server-check` and `cmd=instance-info` run under every role. Each command's roles are on [[Command Line Interface|v2-Command-Line-Interface]].

## What a server refuses

The role is checked at boot, before stored settings are read:

| Case | Answer |
|---|---|
| A request the role does not serve, such as `index.php` on a collector | HTTP 404. A CLI command says which roles it runs under |
| `OWA_SERVER_ROLE` names something that is not a role | HTTP 503 on every request |
| A setting the role needs is missing from `owa-config.php` | HTTP 503 on every request |
| Two queue backends are configured | HTTP 503 on every request |
| A collector with no queue backend | HTTP 503 on every request |

Each refusal writes one line to the error log saying what is wrong. The configuration is not checked while the installer is running, or before `owa-config.php` exists.

## Checking a server

```
php cli.php cmd=server-check
```

Prints the role, what it serves, whether it runs the scheduler, the queue backend, whether beacons are written as they arrive or queued, and anything `owa-config.php` is missing for the role. On a collector it also sends a test message to the queue, then receives and deletes it. With `OWA_TRACKING_URL` set, it requests its own `log.php` through that URL. It exits 1 when something is missing or a test fails.

## The tracking queue

`log.php` writes each beacon to the database as it arrives. With `OWA_QUEUE_TRACKING_EVENTS` set to `true`, it queues each one instead, and the `drain-tracker-ingest` job ingests the queue every minute on the servers whose role runs the scheduler. A collector always queues.

The queue is the file queue, the data directory's `queue/`, unless a queue module's constant is set. `OWA_SQS_QUEUE_URL` makes it AWS SQS. Set one queue module at most.

On a `full` server with `OWA_SQS_QUEUE_URL` but not `OWA_QUEUE_TRACKING_EVENTS`, beacons are still written as they arrive, and only one whose write fails is queued.

`log.php` writes beacons to the file queue's inbox, `logs/incoming-tracking-events/` in the data directory, under names derived from the install. The drain copies each inbox file into the queue's own directory (`async_log_dir`, the data directory's `queue/` by default) and removes it, then moves batches through `unprocessed/` and `processing/` there, and a beacon that fails every retry goes to `dead-letter/`. Only the CLI user writes the queue's directory; the web server user writes the inbox: see [[File System Permissions|v2-File-System-Permissions]]. To drain by hand:

```
php cli.php cmd=drain-tracker-ingest
```

It runs until the queue is empty or its time budget, 45 seconds unless `seconds=` says otherwise, runs out. Processed batches are kept in `archive/`; [[Data Retention|v2-Data-Retention]] says for how long.

A drained batch that cannot be archived or deleted, because of the directory's permissions or a full disk, is renamed `<name>.failed` in `processing/`, with the reason in `<name>.failed.state` beside it. Its events are already ingested, and no drain reads it again. **System health** shows it red under **Tracker ingest** as **Batch set aside**: fix the cause, then delete the file. When `processing/` refuses the rename too, the finding is **Batch not removed**, and each drain tries again to remove it.

1.x's `OWA_QUEUE_EVENTS` is read while `OWA_QUEUE_TRACKING_EVENTS` is not set.

## Collectors and workers on AWS SQS

A collector receives beacons and sends them to SQS. It has no database, and reads no stored settings. A worker drains the queue into the database.

Collector:

```php
define('OWA_SERVER_ROLE', 'collector');
define('OWA_SQS_QUEUE_URL', 'https://sqs.us-east-1.amazonaws.com/123456789012/owa-tracker-ingest');
```

with this in its crontab:

```
* * * * * cd /path/to/owa && php cli.php cmd=drain-tracker-ingest forward_only=1
```

Worker: the database settings, keys and `OWA_PUBLIC_URL` of a `full` server, the same `OWA_SQS_QUEUE_URL`, `OWA_SERVER_ROLE` set to `worker`, and the one `schedule-run` cron entry from [[Scheduled Jobs|v2-Scheduled-Jobs]].

On the servers that build pages and tracking bundles (`full`, `console`, `worker`), set `OWA_TRACKING_URL` to the collectors' address, such as `https://t.example.com/`. Tags and bundles send beacons there. Changing it republishes the bundles. A collector needs neither `OWA_TRACKING_URL` nor `OWA_ASSETS_URL`.

| | |
|---|---|
| The queue setting | `OWA_SQS_QUEUE_URL` activates the AWS SQS module on any server and makes SQS the tracking queue. The Modules screen is not needed |
| Dead-letter queue | The same URL with `-dlq` on the end. The `replay-tracker-ingest` job gives each beacon in it one more try |
| Region | Read from the URL. `OWA_SQS_REGION` overrides it |
| Credentials | The AWS SDK's default chain: the environment, `~/.aws`, then the instance or task role. Or `OWA_SQS_KEY`, `OWA_SQS_SECRET` and, for temporary credentials, `OWA_SQS_TOKEN`. OWA never stores them |
| Creating the queues | The install that drains them creates both: when the module is activated, when the region is saved, by `cmd=tracker-ingest-provision`, and on first use when they are missing. `log.php` never creates a queue |
| When SQS does not answer | A collector keeps the beacon in its file queue. The `forward_only=1` cron entry sends those on once SQS answers again |

### What a collector reads

A collector reads only `owa-config.php` and the defaults. Every setting it consults answers with the install-wide value from there, never a stored value or one set for a Property or Profile.

Before a beacon is queued, a collector removes the identity fields when `log_visitor_pii` is off, and refuses a beacon from an IP address on the install's exclusion list. Anything else that depends on a stored or per-Property setting is applied by the worker as it ingests the queue.

## 1.x constants

| Constant | Instead |
|---|---|
| `OWA_QUEUE_EVENTS` | The 1.x name of `OWA_QUEUE_TRACKING_EVENTS`, still read while that is not set. Rename it |
| `OWA_USE_STATIC_CONFIG_ONLY` | The 1.x switch, still read: stored settings are not read at boot. Set `OWA_SERVER_ROLE` instead, `collector` for a server that only receives beacons |

See also [[Settings|v2-Settings]] for every setting and its constant.
