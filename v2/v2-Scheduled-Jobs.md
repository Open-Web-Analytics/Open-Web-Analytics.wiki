> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Scheduled Jobs|Scheduled-Jobs]].

# Scheduled Jobs

OWA 2.0 runs its periodic work from **one** cron entry. Jobs are registered in
code. An installation can retune them, add its own, or turn one off in
`owa-config.php`, with the same cron entry.

```
* * * * * cd /path/to/owa && php cli.php cmd=schedule-run
```

**This entry is required.** Without it, OWA collects tracking data but shows no
reports. Reports read a reporting cube that only a scheduled job builds. See
[[Reporting Cubes|v2-Reporting-Cubes]].

## Quick start

1. Add the cron entry above.
2. Wait a minute, then check it took:

```bash
/path/to/php cli.php cmd=schedule-status
```

If the dispatcher has never run, that command says so and prints the crontab
line to add. The admin screens show the same warning in a banner.

## Why every minute

The crontab line is **not the schedule**. Each job has its own schedule, and
each run of `schedule-run` (a tick) starts the jobs that are due. Most ticks
start nothing.

A job runs no more often than the crontab line. With `*/5`, a job scheduled
`* * * * *` runs every five minutes, with no warning. Keep the line at every
minute.

A tick that finds nothing due costs one OWA boot, about 66ms. A day of idle
ticks is about 95 seconds of CPU.

## What runs by default

<!-- BEGIN GENERATED: jobs -->

| Job | Runs | Schedule | What it does | Retries |
|---|---|---|---|---|
| `apply-custom-dimensions` | `custom-dimension-apply` | every 15 minutes, at an offset each install derives for itself | Adds the columns for newly registered custom dimensions to the reporting cubes. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `core-update` | `core-update scheduled=1` | hourly, at a minute each install derives for itself | Automatic updates, every hour: four times a day lists OWA's releases for the notifications bell, and downloads and verifies the release to update to; then installs it, in the update window if one is set. The files are copied when the run's other jobs have finished, and the next run finishes the install. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `drain-tracker-ingest` | `drain-tracker-ingest scheduled=1` | every minute | Ingests the beacons waiting in the tracker-ingest queue: every beacon when queueing is on, and any whose write failed and is waiting to be retried. First forwards any beacons the AWS SQS queue refused and the file queue kept. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `fetch-exchange-rates` | `fetch-exchange-rates` | daily, at a time each install derives for itself | Fetches the European Central Bank's reference rates for the last 90 days, which revenue in other currencies is converted at. The first run fetches every day since 1999. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `prune-job-queue` | `jobs-prune` | daily, at a time each install derives for itself | Deletes finished one-off jobs from the job queue: done ones after 7 days, failed ones after 30. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `prune-tracker-ingest-archive` | `prune-event-queue-archives scheduled=1` | daily, at a time each install derives for itself | Deletes the tracking intake's archived batch files older than raw_retention_months, the window event data is kept for. Deletes nothing when that is not set. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `rebuild-cube` | `cube-rebuild` | every 5 minutes, at an offset each install derives for itself | Builds each Property's reporting cube from new events, every 5 minutes. Skips the days that have not changed. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `refresh-geoip-db` | `geoip-update-db scheduled=1` | weekly, on a day and at a time each install derives for itself | Checks whether MaxMind have published a newer GeoLite2 database than the local copy, and downloads it if they have, or if there is no local copy. Does nothing until a MaxMind licence key is set. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `replay-tracker-ingest` | `tracker-ingest-replay scheduled=1` | daily, at a time each install derives for itself | Gives each beacon in the tracker-ingest dead-letter queue one more try, once: one that failed during an outage longer than the retries gets ingested after all. One already replayed is kept for cmd=tracker-ingest-replay: in the file queue until it is replayed, in AWS SQS for the queue's fourteen-day retention, after which SQS deletes it. One older than raw_retention_months is deleted instead. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `rotate-partitions` | `partition-rotate` | daily, at a time each install derives for itself | Keeps the event and reporting tables partitioned ahead of the calendar, and merges old periods into larger partitions. Deletes nothing unless told to keep less history (raw_retention_months, and cube_retention_months per Property). | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |

`fetch-exchange-rates` runs while the `currency_conversion` module is active.
`refresh-geoip-db` runs while the `maxmind_geoip` module is active.

<!-- END GENERATED: jobs -->

The table is produced from the job registrations by
`php cli.php cmd=schedule-status format=markdown`. Run that on your own
installation to see its exact minutes (see the next section).

### Spread schedules

Most daily and frequent jobs do not run on a fixed minute. Each installation
derives its own minute for each job (and, for daily jobs, its own hour), and
keeps it:

- **Daily** jobs run once a day at a derived hour and minute.
- **`core-update`** runs every hour at a derived minute, and lists the releases
  through the update host in four of those hours, also derived, after a derived
  number of seconds.
- **Every-N-minute** jobs (the cube build every 5, custom-dimension columns every
  15) run at a derived offset, for example `3,8,13,…`.

`schedule-status` on your installation shows when each job next runs.

### What the default jobs do not do

- **Nothing is deleted by default.** `rotate-partitions` keeps the event tables
  partitioned ahead of the calendar and merges old periods. It deletes data only
  when the Data Retention settings (`raw_retention_months`, and
  `cube_retention_months` per Property) say to keep less than everything.
- **The visitor store's expiry is not a separate job.** `partition-rotate`
  deletes a visitor-store row once that visitor was last seen more than 14 months
  ago **and** no event of theirs is left in raw. This rule is fixed and is not
  governed by the retention settings.
- **Tracking bundles are not rebuilt on a schedule.** Saving a Profile publishes
  its bundle at once. A change that affects several Profiles queues a one-off
  `publish-trackers` job (see [One-off jobs](#one-off-jobs)), and a release with a
  new tracker republishes bundles when its update is applied with `cmd=core-update-schema`.
- **The user-agent pattern refresh is not scheduled.** `ua-update-definitions`
  downloads the patterns from the uap-core project. To schedule it, add it
  yourself (see below).

## Configuring jobs

Define `OWA_SCHEDULED_JOBS` in `owa-config.php`. It is a single array keyed by
**job name**:

```php
define( 'OWA_SCHEDULED_JOBS', array(

    // Retune a job OWA registers: build the cubes every 15 minutes
    // instead of every 5.
    'rebuild-cube' => array( 'schedule' => '*/15 * * * *' ),

    // Add a job OWA does not register. New entries need both a
    // 'command' and a 'schedule'.
    'refresh-ua-patterns' => array(
        'command'  => 'ua-update-definitions',
        'schedule' => '@monthly',
    ),
) );
```

Turning a built-in job off is a schedule like any other:

```php
'refresh-geoip-db' => array( 'schedule' => 'off' ),
```

The keys an entry can give, all optional on an existing job:

<!-- BEGIN GENERATED: job-config-keys -->

| Key | Meaning |
|---|---|
| `command` | The CLI command to run. Required for a job OWA does not register itself. |
| `schedule` | A cron expression, an `@` alias, or `off`. Required for a job OWA does not register itself. |
| `params` | Arguments passed to the command, as `name => value` pairs: `array( 'days' => 3 )` runs the command with `days=3`. |
| `description` | A sentence for the System Health screen and `schedule-status`. |
| `retry` | The job's retry policy: `array( 'max_attempts' => 3, 'backoff' => array( 60, 300 ) )`, either key alone. Replaces the registered job's; the command's and the default fill in what it leaves out. See [Retries](#retries). |

<!-- END GENERATED: job-config-keys -->

**The array key is the job's name; `command` is what runs.** The same command can
be scheduled more than once, under different names. The shipped jobs' names
differ from their commands: `rotate-partitions` runs `partition-rotate`, and
`rebuild-cube` runs `cube-rebuild`.

The key is matched against job names only. A key matching no registered job name
is read as a new job: `'cube-rebuild' => array( 'schedule' => ... )` does not
configure `rebuild-cube`, and is refused as an incomplete new entry. The name is also what `schedule-status` prints and what
`schedule-run job=<name>` takes.

### Overrides are per key

Giving only `params` keeps the registered schedule. Giving only `schedule` keeps
the registered arguments.

### What happens to a bad entry

A refused entry is skipped with a notice that names it. Other entries apply. **A refused override of a shipped job leaves that job running as shipped**; a refused new job is not added.

| Case | What happens |
|---|---|
| `OWA_SCHEDULED_JOBS` is not an array | Ignored, with no notice. |
| An entry is not an array | Refused. |
| An entry has a key not in the table above | Refused, the key named. |
| `command` names something unregistered | Refused. |
| `command` is one of the commands below | Refused, whatever the job's name. |
| `retry` cannot be used | Refused. |
| New entry missing `command` or `schedule` | Refused. |
| `schedule` cannot be parsed | Applied: that job never runs, and is **never** given a default. |
| `schedule` is `off` | Still registered and still listed, never due. |

These commands are never scheduled:

<!-- BEGIN GENERATED: job-refused-commands -->

| Command |
|---|
| `core-install` |
| `core-update-schema` |
| `reset-secrets` |

<!-- END GENERATED: job-refused-commands -->

`core-install` still runs as a one-off job: the Updates screen's **Install now** queues it.

`cmd=schedule-status` shows each of these against the job it affects.

## Schedules

Standard five-field cron expressions, plus the usual shorthands:

<!-- BEGIN GENERATED: cron-aliases -->

| Alias | Expression | In words |
|---|---|---|
| `@yearly` / `@annually` | `0 0 1 1 *` | yearly, on 1 January at 00:00 |
| `@monthly` | `0 0 1 * *` | monthly, on the 1st at 00:00 |
| `@weekly` | `0 0 * * 0` | weekly, on Sunday at 00:00 |
| `@daily` / `@midnight` | `0 0 * * *` | daily at 00:00 |
| `@hourly` | `0 * * * *` | hourly, on the hour |

<!-- END GENERATED: cron-aliases -->

All five fields support `*`, a number, a list (`1,3,5`), a range (`1-5`) and a
step (`*/15`). Day-of-week is `0`–`6` with `0` = Sunday.

Schedules are read in **your installation's configured timezone**, the same one
reports are rendered in.

When *both* day-of-month and day-of-week are restricted, they are **OR**'d, as in
standard cron: `0 0 1 * 1` means "the 1st, and every Monday".

## A missed job runs once, not once per miss

A job is due from its scheduled time until it has run. A tick that arrives late
still runs it. If the machine is off for three days, a daily job runs **once**
when it comes back.

Anything you schedule must be **convergent**: one run after a gap must leave the
same state as several runs would have. A job that processes only "yesterday's
data" skips days after a gap, with no error.

## A run has a time budget

One `schedule-run` tick starts new jobs for a fixed time budget (see
[Limits](#limits)). The budget is checked before each job starts, never during
one. Jobs still due when it runs out stay due and start at the next tick.

## Retries

Every job, scheduled or one-off, runs under a **retry policy** with two keys:

| Key | Meaning |
|---|---|
| `max_attempts` | The attempts a run gets, the first included. A whole number of at least 1, or `null` for no limit. |
| `backoff` | The seconds to wait before each retry, in order. The last one repeats. |

If a run fails, it is tried again after each wait in turn, up to
`max_attempts` in all. Then that run has failed:

- a **one-off job** is kept as `failed`, with its error, until you retry or
  delete it ([One-off jobs](#one-off-jobs));
- a **scheduled job** runs again at its next scheduled time. A retry still
  waiting then does not run.

A scheduled job's waits are counted from the run's scheduled time: with
`backoff` 60, 300, attempt 2 may start a minute after it and attempt 3 six
minutes after it. A one-off job's waits are counted from its last failure. A
wait that passed while the scheduler was not running is not made up.

**Where a policy comes from**, each filling in what the one above leaves out:

1. the job's own: the `retry` key of its `OWA_SCHEDULED_JOBS` entry, or the
   policy its module registers or queues it with (see
   [For developers](#for-developers-registering-a-job));
2. its command's default;
3. the default for its kind (see [Limits](#limits)).

```php
define( 'OWA_SCHEDULED_JOBS', array(
    'refresh-geoip-db' => array( 'retry' => array( 'max_attempts' => 4, 'backoff' => array( 600 ) ) ),
) );
```

A policy that cannot be used (an unknown key, `max_attempts` of 0, an empty
`backoff`) is refused: an `OWA_SCHEDULED_JOBS` entry that gives one is skipped
with a notice. The table under [What runs by default](#what-runs-by-default) and
`schedule-status` show each job's retries in words.

**A run can give up.** A command that meets a failure a retry would meet
again ends the run with no attempts left, whatever the policy says. The
recorded message starts `Gave up, not retried`. A run that used its last
attempt says `No attempts left, not retried`. These give up:

| Command | When |
|---|---|
| Any command | Given an argument it cannot use, or one it does not take. A job's arguments are the same on every attempt. |
| `geoip-update-db` | MaxMind rejects the licence key. |
| `core-update` | The temporary directory cannot be written, files belong to another user, or a download or install failed. The next hourly run tries again, and a failed install is tried again 6 hours later. |
| `core-install` | Anything but another install already running. |

## One-off jobs

Some work is queued to run once: republishing tracking bundles after a change
that affects several Profiles, or rebuilding a cube after its retention window
was lengthened. These go into the `owa_job_queue` table, and `schedule-run`
drains it after the scheduled jobs, in what is left of the time budget.

- **A job whose process dies** (a fatal error, the OOM killer, a reboot) runs
  again once its lease passes.
- **Failures are retried by the job's [retry policy](#retries).** A job that
  uses up its attempts, or gives up, stays in the queue as `failed`, with its
  error, until you retry or delete it.
- **Duplicates collapse.** A job queued with a key that is already pending
  updates that job instead of adding another.
- **Finished jobs are pruned** by the `prune-job-queue` job, once they are older
  than the times in [Limits](#limits).
- **Only some commands can be queued.** The drain runs each job as the
  scheduler's user, and runs only commands marked as queueable. OWA's are
  `publish-trackers`, `cube-rebuild`, `core-update` and `core-install`. A job
  naming any other command is marked `failed` without running ("reset-secrets
  cannot be queued.").
- **A queued job takes only the arguments its command declares**, as a
  scheduled job does. One naming any other is recorded as failed and not run.
- **A queued job never runs with `force`.** The argument is dropped before the
  job runs.

`cmd=jobs` lists the queue's counts and its most recent jobs:

<!-- BEGIN GENERATED: cli-jobs -->

| Argument | Value | Default | Description |
|---|---|---|---|
| `status=<pending\|running\|failed\|done>` | One of `pending`, `running`, `failed`, `done`. |  | List only jobs in this state. |
| `limit=<n>` | A whole number of at least 1. | `50` | How many to list. |

<!-- END GENERATED: cli-jobs -->

`cmd=jobs-retry` makes a failed job due now, with its attempts cleared:

<!-- BEGIN GENERATED: cli-jobs-retry -->

| Argument | Value | Default | Description |
|---|---|---|---|
| `id=<id\|all>` | Text. | Required | The job to retry, or all for every failed job. |

<!-- END GENERATED: cli-jobs-retry -->

`cmd=jobs-forget` deletes one job, whatever its state:

<!-- BEGIN GENERATED: cli-jobs-forget -->

| Argument | Value | Default | Description |
|---|---|---|---|
| `id=<id>` | Text. | Required | The job to delete. |

<!-- END GENERATED: cli-jobs-forget -->

`cmd=jobs-prune` prunes finished jobs now.

`cmd=schedule-status` also prints the queue's counts, along with anything the
System Health screen finds wrong with it.

## The System Health screen

**Settings → Server configuration → System health** shows the scheduler's state alongside the
rest of the installation's background work. It requires the `edit_modules`
capability. Its sections include:

- **Scheduler**: whether the dispatcher is running.
- **Recurring jobs**: each job with its **Schedule**, **Last run**, **Outcome**
  and **Next** run. Hover over a job's name for its description.
- **Job queue**: the one-off jobs, and each failed job with its command, attempts
  and error.
- A section of each active module that adds one, after Base's: **GeoIP**, with
  the MaxMind module's web service as its lookup method, shows the last failed
  lookup. See [[MaxMind GeoIP|v2-MaxMind-GeoIP#the-maxmind-web-service]].

![The System Health screen: scheduler, recurring jobs and job queue](images/v2/scheduled-jobs-system-health.png)

## Commands

The scheduler is driven by two commands. Both are also in the
[[Command Line Interface|v2-Command-Line-Interface]] reference.

### schedule-run

The dispatcher, and the only one that belongs in cron. Besides running what is
due, it takes:

<!-- BEGIN GENERATED: cli-schedule-run -->

| Argument | Value | Default | Description |
|---|---|---|---|
| `--dry-run` | A switch. |  | Report what would run, release or prune, and change nothing. |
| `job=<name>` | Text. |  | With --force or --force-release: the job to act on. |
| `--force` | A switch. |  | With job=: run the job now, whatever its schedule. |
| `--force-release` | A switch. |  | With job=: drop a lock left by a process that died. |
| `--prune-orphans` | A switch. |  | Forget the state of jobs that are no longer registered. |

<!-- END GENERATED: cli-schedule-run -->

`--force` needs `job=`; without it the command is a usage error and exits 2.
With `--dry-run`, `--prune-orphans` and `--force-release` print what they would
prune or release, and change nothing.

A tick with nothing to do is **silent** and writes nothing.

### schedule-status

Read-only. It runs while schema updates are pending.

For each job it shows the schedule and **where it came from** (`code`, `config`,
or `config-override`), when it is next due, and how its last run went. It flags a
job whose arguments have changed since its last run.

## Why a job is not running

`schedule-status` states at the top of its report the two causes that stop every
job:

| It reports | Meaning |
|---|---|
| Schema updates are pending, so the dispatcher runs only `core-update` | Every other job waits until `cmd=core-update-schema` is run. |
| This server does not run the scheduler | Its [[server role\|v2-Server-Roles]] is not `full`. |

For each job, it then works through the remaining causes in order and prints the
first that applies on the job's `ACTION` line:

| It reports | Meaning |
|---|---|
| Names a command that is not registered | The job can never run. |
| The schedule cannot be read | The job never runs, and is not given a default. |
| Running now | A lock is held, and since when. |
| A lock whose lease expired | The run holding it died. It is taken over at the next tick, or drop it with `--force-release`. |
| Overdue, never finished | The last run was killed mid-run: a fatal error or the OOM killer. |
| Overdue, failing since… | With the recorded reason and the job's [retry policy](#retries). |
| Overdue, declined to act | The last run refused, and why. |
| Overdue, and no job has ever recorded a run | The dispatcher has never run. Prints the crontab line to add. |
| Overdue, but another job ran recently | The dispatcher is alive and the problem is specific to this job. |
| Overdue, and nothing above explains it | **The dispatcher does not appear to be running.** Prints the crontab line to check. |

A job whose schedule is `off` is listed and not flagged. A job is not called
overdue until it is later than the grace in [Limits](#limits). Jobs that are no longer registered
are listed separately as orphaned (see [Removing a job](#removing-a-job)).

### Pending schema updates stop every job but core-update

After deploying a release that changes the schema, the dispatcher runs only
`core-update` until `php cli.php cmd=core-update-schema` has applied the
updates. Every other scheduled job, and every queued job, waits. Cubes are not
rebuilt in that time, and reports stop advancing. `schedule-run job=<name>` for
another job is refused, and so are `--prune-orphans` and `--force-release`.

`core-update` can install a release that fixes a failed update (see
[[Automatic Updates|v2-Automatic-Updates]]).

A release that changes only the tracker also asks for `cmd=core-update-schema`, but does not
stop jobs.

### The admin banner

The admin screens warn when the dispatcher has stopped:

| Banner | When |
|---|---|
| **OWA's Job Scheduler is not running.** | The dispatcher has never run. The banner shows the crontab line to add. |
| **OWA's Job Scheduler may have stopped.** | It has been silent for longer than the window in [Limits](#limits), which is counted in intervals of the most frequent registered job. With the shipped jobs, that is two hours. The banner says when it last ran. |

## A job does not overlap itself while its lease holds

Each job takes its own lock while it runs. If a job is still working when the
next tick arrives, that tick **skips it**, and the job runs at the first tick
after the lock clears.

A long cube build does not hold up `rotate-partitions`. A `cube-rebuild` run by
hand while the scheduled one runs skips each cube the other holds.

Each lock carries a **lease**. If the process holding it dies, the next tick
after the lease expires takes the lock over. A running job is not stopped when
its lease expires. A run that outlives its lease without renewing it can overlap
the next one. A run that renews its lease after another run has taken it over
stops there, and records no outcome: the run holding the lease records its own.
The lease of `drain-tracker-ingest` is twice its time budget. The lease of
`cube-rebuild` is ten minutes, renewed after each partition. The lease of
`apply-custom-dimensions` is 15 minutes, renewed after each cube.

The command sets the lease, and it is **not configurable**. A command that sets none gets the default in
[Limits](#limits). To clear a stuck lock:

```bash
/path/to/php cli.php cmd=schedule-run --force-release job=rotate-partitions
```

Add `--dry-run` to print the lock's holder and when it was taken, without
releasing it.

## Removing a job

Take it out of `OWA_SCHEDULED_JOBS`, or deactivate the module that registered it,
and it stops running immediately.

**Its history is kept.** `schedule-status` lists it under "orphaned". Nothing is
deleted automatically. To clear the orphaned jobs:

```bash
/path/to/php cli.php cmd=schedule-run --prune-orphans
```

Add `--dry-run` to list the jobs it would prune, without pruning them.

Put a job back and it resumes. If a scheduled time passed while it was out, it
is due, and runs **once**.

## Turning the whole scheduler off

Remove the `schedule-run` line from crontab. **Reports stop advancing while it
is off.** To stop one job, give it the schedule `off` in `OWA_SCHEDULED_JOBS`.

The scheduler runs on the server whose [[role|v2-Server-Roles]] is `full`.
On any other, `cmd=schedule-run` is refused and exits 1, and
`schedule-status` says so at the top of its report.

## Limits

These are fixed in code and cannot be configured.

<!-- BEGIN GENERATED: job-limits -->

| Limit | Value |
|---|---|
| Time one `schedule-run` tick may spend starting jobs | 4 minutes |
| A job's lock lease when its command sets none | 6 hours |
| How late a job can be before it is called overdue | one occurrence or 15 minutes, whichever is longer |
| Silence before the admin banner says the scheduler may have stopped | 3 intervals of the most frequent registered job, at least 2 hours and at most 40 days |
| A recurring job's retries, unless it or its command has a policy | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| Attempts a one-off job gets, unless it or its command has a policy | 3 |
| Wait before a failed one-off job is retried | 1 minute, then 5 minutes |
| A one-off job's lease, unless its command declares a JOB_LEASE | 5 minutes |
| How long a done one-off job is kept | 7 days |
| How long a failed one-off job is kept | 30 days |

<!-- END GENERATED: job-limits -->

## For developers: registering a job

In a module's `registerJobs()`:

```php
function registerJobs() {

    // registerJob( name, command, schedule, params, description, while_updates_pending, retry )
    $this->registerJob(
        'rotate-partitions', 'partition-rotate',
        \OWA\Core\Cron::dailySpreadFor( $this->jobSeed( 'rotate-partitions' ) ), array(),
        'Keeps the event and reporting tables partitioned ahead of the calendar.' );
}
```

Give the name, command, schedule and params every time. `$command` does not
default to `$name`. The last argument, or the `retry` key of a job in the
module's `config/jobs.php`, is the job's own [retry policy](#retries). The description is a sentence or two for an
administrator: the System Health screen shows it, and it becomes the job's entry
in the generated table on this page.

For a daily or frequent job, use `Cron::dailySpreadFor()` or
`Cron::minutelySpreadFor( $seed, $minutes )` (where `$minutes` divides 60) in
place of a fixed time.

A job **is** a CLI command. Anything scheduled can be run by hand with the same
command, and produces the same output. The dispatcher applies the command's own
capability check.

Two rules for anything you register:

- It must be **convergent** (see above).
- If it is loop-shaped and long-running, call `$this->heartbeat()` every so often
  to extend its lock. The dispatcher runs your job in-process, and does not
  extend the lock itself. `heartbeat()` does nothing when the command is run by hand.

To report an outcome:

```php
return $this->refuse( 'nothing to do, and here is why' );   // declined; occurrence consumed
return $this->fail( 'it went wrong' );                      // failed; retried by the retry policy; exit code 1
return $this->fail( 'the key was rejected', true );         // failed, gave up: not retried; exit code 1
return $this->usageError( 'from= takes yyyymmdd' );          // failed, gave up; exit code 2
```

Give up (`fail( $msg, true )`) only for a failure the command can name that a
retry would meet again: a rejected credential, a required setting missing, the
thing it works on deleted. Let anything else be retried.

A command takes only the arguments its `usage()` declares. From `cli.php`,
any other argument is refused, and the command does nothing and exits 2. A job
whose `params` name one is recorded as failed and not run.

A command that says nothing is recorded as `ok`.

To queue a command to run once from your own code:

```php
\OWA\Core\CoreAPI::enqueueJob( 'my-command', array( 'site' => $site_id ), 'my-command:' . $site_id );
```

The third argument is the dedupe key. The command's controller must declare
`const QUEUEABLE = true;`, or `enqueueJob()` returns `false`, logs `Not queueing
"my-command": it cannot be queued.`, and queues nothing. The web server user can
write the job table, and a queued job runs with the arguments written there.
Declare `QUEUEABLE` only on a command that can run with any arguments its
`usage()` accepts. The fifth argument is the job's own [retry
policy](#retries); a command declares its default with a static `retryPolicy()`
on its controller, and a fixed lock lease as `const JOB_LEASE`.

## See also

- [[Command Line Interface|v2-Command-Line-Interface]]
- [[Reporting Cubes|v2-Reporting-Cubes]]
- [[Custom Dimensions|v2-Custom-Dimensions]]

## Changes from 1.x

- If your 1.x installation ran `partition-rotate` or `processEventQueue` from its
  own crontab lines, remove them. The job lock does not cover a command run from
  another crontab line, and both run. 1.x's event queue does not exist in 2.0.
- `rotate-partitions` takes no `keep=` argument, and a run given one is refused.
  Retention is set by the Data Retention settings; see
  [[Upgrading from 1.x|Upgrading-from-1.x#retention]].
