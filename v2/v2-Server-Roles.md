> **This is the documentation for OWA 2.0, which has not been released yet.** For the current release, see [[Home]].

By default one server does everything, as the `full` role. To split an install across servers, give each one a role with `OWA_SERVER_ROLE` in its `owa-config.php`. The servers share the database, and collectors and the `full` server share a queue.

An install has exactly one `full` server. It is the only server that runs the scheduler.

## The roles

| Role | Serves | Scheduler | Database | Needs in `owa-config.php` |
|---|---|---|---|---|
| `full` (the default) | `log.php`, the admin and report screens (`index.php`), the REST API (`api/`), the CLI, the installer | yes | yes | The database settings, the four keys and salts, `OWA_SECRET`, `OWA_PUBLIC_URL`; with collectors, their `OWA_SQS_QUEUE_URL` |
| `collector` | `log.php`, and the CLI commands marked for it | no | **no** | `OWA_SERVER_ROLE`, `OWA_SECRET` and a queue other than the file queue, such as `OWA_SQS_QUEUE_URL` |
| `api` | The REST API, and the CLI commands marked for it | no | yes | As `full` |

A comma list combines roles, such as `collector,api`. `full` in a list is all of them.

The Profiles' tracking bundles, `public/tracker/`, are written on the `full` server only, by its scheduler. A Profile created or saved on any server, through the admin screens or `POST /v1/sites` on an `api` server, queues its bundle in the shared database, and the `full` server's scheduler writes it within a minute. Serve `public/tracker/` from the `full` server, or copy it from there to where your tags load it. See [[Tracking Tag|v2-Tracking-Tag#how-bundles-are-published]].

`cmd=server-check` and `cmd=instance-info` run under every role. Each command's roles are on [[Command Line Interface|v2-Command-Line-Interface]].

## What a server refuses

The role is checked at boot:

| Case | Answer |
|---|---|
| A request the role does not serve, such as `index.php` on a collector | HTTP 404. A CLI command says which roles it runs under |
| `OWA_SERVER_ROLE` names something that is not a role | HTTP 503 on every request |
| `OWA_SERVER_ROLE` names `worker` or `console`, roles of earlier 2.0 code | HTTP 503 on every request. The error log names the roles there are |
| A setting the role needs is missing from `owa-config.php` | HTTP 503 on every request |
| A key or salt on a server with a database is empty, shorter than 32 characters or the example value from `owa-config-dist.php` | HTTP 503 on every web request, beacons included. A CLI command runs and prints a warning |
| `OWA_SECRET` is not defined | HTTP 503 on every request, CLI commands included. On a server with a database, from the upgrade's update 106 on |
| `OWA_SECRET` is empty, shorter than 32 characters or the example value, on any server | HTTP 503 on every web request, beacons included. A CLI command runs and prints a warning |
| Two queue backends are configured | HTTP 503 on every request |
| A collector with no queue backend | HTTP 503 on every request |

Each refusal writes one line to the error log saying what is wrong. The configuration is not checked while the installer is running, or before `owa-config.php` exists.

## Updating the servers

Automatic updates update the `full` server only (see [[Automatic Updates|v2-Automatic-Updates]]). Your deploy updates the `collector` and `api` servers, to the release the `full` server runs.

## Checking a server

```
php cli.php cmd=server-check
```

Prints the role, what it serves, and anything `owa-config.php` is missing for the role. When nothing is missing, it runs the checks the role uses, and lists only those:

| Check | Roles | What it does |
|---|---|---|
| Database | `full`, `api` | Connects and runs `SELECT 1` |
| Scheduler | `full` | Whether cron is running `schedule-run` |
| Queue backend | `full`, `collector` | Names the tracking queue's backend |
| Queue | `full`, with SQS | One `GetQueueAttributes` call: the approximate number of messages waiting, and the dead-letter queue and receive limit of its redrive policy. A queue with no redrive policy fails |
| Queue send | `collector` | Sends one test message to the queue. It receives nothing and reads no attributes, so an IAM policy that allows only `sqs:SendMessage` passes. The drain deletes the test message |
| Tracking URL | `collector`, with `OWA_TRACKING_URL` | Requests its own `log.php` through that URL, with no event |
| REST API | `full`, `api` | Requests `base/v1/sites` at `rest_api_url` twice: with no credentials it expects 401 with "Check the API credentials or this user's permissions."; with `Authorization: Bearer x` it expects 401 with "The application password in the Authorization header was not accepted." The second answer shows the web server passes the `Authorization` header to PHP. Neither request writes anything |

A combined role runs the checks of each of its roles. It exits 1 when something is missing or a check fails.

## The tracking queue

`log.php` writes each beacon to the database as it arrives. With `OWA_QUEUE_TRACKING_EVENTS` set to `true`, it queues each one instead, and the `drain-tracker-ingest` job ingests the queue every minute on the `full` server. A collector always queues.

The queue is the file queue, the data directory's `queue/`, unless a queue module's constant is set. `OWA_SQS_QUEUE_URL` makes it AWS SQS. Set one queue module at most.

On a `full` server with `OWA_SQS_QUEUE_URL` but not `OWA_QUEUE_TRACKING_EVENTS`, beacons are still written as they arrive, and only one whose write fails is queued.

`log.php` writes beacons to the file queue's inbox, `logs/incoming-tracking-events/` in the data directory. The drain moves each inbox file into the queue's directory (`async_log_dir`, by default the data directory's `queue/`), then through `unprocessed/` and `processing/` there. A beacon that fails every retry goes to `dead-letter/`. The web server user writes the inbox, and only the CLI user writes the queue's directory: see [[File System Permissions|v2-File-System-Permissions]]. To drain by hand:

```
php cli.php cmd=drain-tracker-ingest
```

It runs until the queue is empty or its time budget runs out: 45 seconds, or the `seconds=` argument. Processed batches are kept in `archive/`; [[Data Retention|v2-Data-Retention]] says for how long.

A drained batch that cannot be archived or deleted, because of the directory's permissions or a full disk, is renamed `<name>.failed` in `processing/`, with the reason in `<name>.failed.state` beside it. Its events are already ingested, and no drain reads it again. **System health** shows it red under **Tracker ingest** as **Batch set aside**: fix the cause, then delete the file. When the rename fails too, the finding is **Batch not removed**, and each drain tries again to remove the batch.

## Collectors on AWS SQS

A collector receives beacons and sends them to SQS. It has no database, and reads no stored settings. The `full` server drains the queue into the database.

Collector:

```php
define('OWA_SERVER_ROLE', 'collector');
define('OWA_SQS_QUEUE_URL', 'https://sqs.us-east-1.amazonaws.com/123456789012/owa-tracker-ingest');
define('OWA_SECRET', 'RANDOM');
```

with a random string of at least 32 characters in place of `RANDOM`, such as the output of `php -r "echo bin2hex(random_bytes(32)), PHP_EOL;"`. It names the collector's own error log and file-queue files, so it need not match the `full` server's. See [[Configuration|v2-Configuration#owa_secret]].

with this in its crontab:

```
* * * * * cd /path/to/owa && php cli.php cmd=drain-tracker-ingest forward_only=1
```

The `full` server: the same `OWA_SQS_QUEUE_URL`, and the one `schedule-run` cron entry from [[Scheduled Jobs|v2-Scheduled-Jobs]].

On the `full` server, which builds pages and tracking bundles, set `OWA_TRACKING_URL` to the collectors' address, such as `https://t.example.com/`. Tags and bundles send beacons there. After changing it, run `php cli.php cmd=publish-trackers`. A collector needs neither `OWA_TRACKING_URL` nor `OWA_ASSETS_URL`.

| | |
|---|---|
| The queue setting | `OWA_SQS_QUEUE_URL` activates the AWS SQS module on any server and makes SQS the tracking queue |
| Dead-letter queue | The same URL with `-dlq` on the end. The `replay-tracker-ingest` job gives each beacon in it one more try |
| Region | Read from the URL. `OWA_SQS_REGION` overrides it |
| Credentials | The AWS SDK's default chain: the environment, `~/.aws`, then the instance or task role. Or `OWA_SQS_KEY`, `OWA_SQS_SECRET` and, for temporary credentials, `OWA_SQS_TOKEN`. OWA never stores them |
| Creating the queues | The install that drains them creates both: when the module is activated, when the region is saved, by `cmd=tracker-ingest-provision`, and on first use when they are missing. `log.php` never creates a queue |
| When SQS does not answer | A collector keeps the beacon in its file queue. The `forward_only=1` cron entry sends those on once SQS answers again |

### What a collector reads

A collector reads only `owa-config.php` and the defaults. Settings stored in the database, and settings for a Property or Profile, do not apply on a collector.

A collector queues each beacon with the address it chose, unmasked. The `full` server applies the Profile's **Excluded IP Addresses** (`excluded_ips`) and **Anonymize IP Addresses** (`anonymize_ips`) as it ingests the queue: it drops an event whose address is excluded, then masks the address when the Profile anonymizes. Other stored and per-Profile settings, such as **URL Parameters** (`query_string_filters`), are applied by the `full` server as it ingests the queue too.

Until it is ingested, a beacon's full address is in the queue: SQS, or the collector's file queue while SQS does not answer. A beacon that is not ingested in six attempts moves to the dead-letter queue (`-dlq`) with it, and stays there until it is replayed or deleted. See [[Privacy|v2-Privacy#on-a-collector-server]].

## Changes from 1.x

| Constant | Instead |
|---|---|
| `OWA_QUEUE_EVENTS` | The 1.x name of `OWA_QUEUE_TRACKING_EVENTS`, still read while that is not set. Rename it |
| `OWA_USE_STATIC_CONFIG_ONLY` | Not read. A server with a database reads stored settings; a collector reads none. Set `OWA_SERVER_ROLE` to `collector` for a server that only receives beacons |

See also [[Settings|v2-Settings]] for every setting and its constant.
