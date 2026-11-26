> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Scheduled Jobs|Scheduled-Jobs]].

# Scheduled Jobs

OWA 2.0 runs its periodic work from **one** cron entry. Jobs are registered in
code, and any installation can retune them, add its own, or turn one off without
touching crontab again.

```
* * * * * cd /path/to/owa && php cli.php cmd=schedule-run
```

**In 2.0 this entry is required.** Reports read a reporting cube that only a
scheduled job builds, so an installation without the cron entry collects
tracking data but shows no reports. See [[Reporting Cubes|v2-Reporting-Cubes]].

## Quick start

1. Add the cron entry above.
2. Wait a minute, then check it took:

```bash
/path/to/php cli.php cmd=schedule-status
```

If the dispatcher has never run, that command says so and prints the crontab
line to add. The admin screens show the same warning in a banner.

## Why every minute

The crontab line is **not the schedule**. It is the *resolution floor*: how
finely the schedules below can be expressed. Each job decides for itself how
often it actually runs, and most ticks start nothing.

A minute is the finest interval cron can express, so the floor never binds and a
schedule always means what it says. A coarser entry such as `*/5` would let you
configure a job for `* * * * *` and have it silently run every five minutes.

A tick that finds nothing due costs one OWA boot, measured at about 66ms. A full
day of idle ticks is roughly 95 seconds of CPU.

## What runs by default

<!-- BEGIN GENERATED: jobs -->

| Job | Runs | Schedule | What it does | Retries |
|---|---|---|---|---|
| `apply-custom-dimensions` | `custom-dimension-apply` | every 15 minutes, at an offset each install derives for itself | Adds the columns for newly registered custom dimensions to the reporting cubes. Adding one rebuilds the table, which is too slow for the request that registered it. With nothing pending it is one quick read. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `core-update` | `core-update scheduled=1` | hourly, at a minute each install derives for itself | Automatic updates, every hour: four times a day lists OWA's releases for the notifications bell, and downloads and verifies the release to update to; then installs it, in the update window if one is set. The files are copied when the run's other jobs have finished, and the next run finishes the install. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `drain-tracker-ingest` | `drain-tracker-ingest scheduled=1` | every minute | Ingests the beacons waiting in the tracker-ingest queue: every beacon when queueing is on, and any whose write failed and is waiting to be retried. First forwards any beacons the AWS SQS queue refused and the file queue kept. A minute with nothing waiting costs a few file checks. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `prune-job-queue` | `jobs-prune` | daily, at a time each install derives for itself | Deletes finished one-off jobs from the job queue: done ones after 7 days, failed ones after 30. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `prune-tracker-ingest-archive` | `prune-event-queue-archives scheduled=1` | daily, at a time each install derives for itself | Deletes the tracking intake's archived batch files older than raw_retention_months, the window event data is kept for. Deletes nothing when that is not set. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `rebuild-cube` | `cube-rebuild` | every 5 minutes, at an offset each install derives for itself | Builds each Property's reporting cube from new events, so reports are at most a few minutes behind. Skips the days that have not changed. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `refresh-geoip-db` | `geoip-update-db scheduled=1` | weekly, on a day and at a time each install derives for itself | Checks whether MaxMind have published a newer GeoLite2 database than the local copy, and downloads it if they have, or if there is no local copy. The check does not count against the MaxMind account's download limit. Does nothing until a MaxMind licence key is set. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `replay-tracker-ingest` | `tracker-ingest-replay scheduled=1` | daily, at a time each install derives for itself | Gives each beacon in the tracker-ingest dead-letter queue one more try, once: one that failed during an outage longer than the retries gets ingested after all. One already replayed is kept for cmd=tracker-ingest-replay: in the file queue until it is replayed, in AWS SQS for the queue's fourteen-day retention, after which SQS deletes it. One older than raw_retention_months is deleted instead. | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |
| `rotate-partitions` | `partition-rotate` | daily, at a time each install derives for itself | Keeps the event and reporting tables partitioned ahead of the calendar, and merges old periods so the tables stay within the server's open-file limit. Deletes nothing unless told to keep less history (raw_retention_months, and cube_retention_months per Property). | until the next run, waiting 1 minute and doubling to 1 hour, then every 1 hour |

`refresh-geoip-db` runs while the `maxmind_geoip` module is active.

<!-- END GENERATED: jobs -->

The table is produced from the job registrations by
`php cli.php cmd=schedule-status format=markdown`. Run that on your own
installation to see its exact minutes (see the next section).

### Spread schedules

Most daily and frequent jobs do not run on a fixed minute. Each installation
derives its own minute (and, for daily jobs, its own hour) from a seed that is
stable for that installation and includes the job's name, and keeps it:

- **Daily** jobs run once a day at a derived hour and minute, not at midnight.
  Several OWA installations often share one database server.
- **`core-update`** runs every hour at a derived minute, and lists the releases
  through the update host in four of those hours, also derived, after a derived
  number of seconds.
- **Every-N-minute** jobs (the cube build every 5, custom-dimension columns every
  15) run at a derived offset, for example `3,8,13,…` rather than `0,5,10,…`.

Because the minute is derived from the installation, `schedule-status` on your
install is the authority for when a job next runs.

### What the default jobs do not do

- **Nothing is deleted by default.** `rotate-partitions` keeps the event tables
  partitioned ahead of the calendar and merges old periods. It deletes data only
  when the Data Retention settings (`raw_retention_months`, and
  `cube_retention_months` per Property) say to keep less than everything. It
  takes no `keep=` argument, and a run given one is refused. See
  [[Upgrading from 1.x|Upgrading-from-1.x#retention]].
- **The visitor store's expiry is not a separate job.** `partition-rotate`
  deletes a visitor-store row once that visitor was last seen more than 14 months
  ago **and** no event of theirs is left in raw. This rule is fixed and is not
  governed by the retention settings.
- **Tracking bundles are not rebuilt on a schedule.** Saving a Profile publishes
  its bundle at once. A change that affects several Profiles queues a one-off
  `publish-trackers` job (see [One-off jobs](#one-off-jobs)), and a release with a
  new tracker republishes bundles when its update is applied with `cmd=core-update-schema`.
- **The user-agent pattern refresh is not scheduled**, because it makes an
  outbound request to a third party. That is an administrator's decision, not
  something an upgrade should start doing. Add it yourself if you want it (see
  below).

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

**The array key is the job's identity; `command` is what runs.** They are separate
so the same command can be scheduled more than once under different names. The
shipped jobs show the split: `rotate-partitions` runs `partition-rotate`,
`rebuild-cube` runs `cube-rebuild`.

The key is matched against the **name**, never the command. A key matching no
registered job name is read as a new job, so `'cube-rebuild' => array( 'schedule'
=> ... )` does not configure `rebuild-cube`; it is refused as an incomplete new
entry. The name is also what `schedule-status` prints and what
`schedule-run job=<name>` takes.

### Overrides are per key

Giving only `params` keeps the registered schedule. Giving only `schedule` keeps
the registered arguments. You never have to restate a value you did not mean to
change.

### What happens to a bad entry

A mistake disables **that job and nothing else**.

| Case | What happens |
|---|---|
| `command` names something unregistered | Refused, named in a notice. Other jobs run. |
| `command` is one of the commands below | Refused. Checked against the *command*, so a different job name cannot get one past. |
| `schedule` cannot be parsed | That job never runs, and is **never** given a default. |
| New entry missing `command` or `schedule` | Refused, named. |
| `schedule` is `off` | Still registered and still listed, never due. |

These commands are never scheduled:

<!-- BEGIN GENERATED: job-refused-commands -->

| Command | Why it is refused |
|---|---|
| `install` | Re-runs schema installation. |
| `core-update-schema` | Changes the schema underneath the running process. |
| `reset-secrets` | Rewrites owa-config.php. |

<!-- END GENERATED: job-refused-commands -->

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

Each job records the **occurrence** its last run satisfied. Being due is then
"has a matching moment passed since then", not "is it exactly 04:00 now". A job
stays due until it has actually run, and a tick that arrives late still runs it.

If the machine is off for three days, a daily job runs **once** when it comes
back, not three times.

So anything you schedule must be **convergent, not incremental**:

> A scheduled job must leave the same state after one run following a gap as
> several runs would have.

`partition-rotate` extends *to* a boundary computed from today. `cube-rebuild`
catches up on its own: it walks back from today past every partition that has
not settled since it was last built, and rebuilds forward, oldest first, from
there. A job that processes only
"yesterday's data" would silently skip days after a gap.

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
- a **scheduled job** runs again at its next scheduled time. That is the
  schedule, not a retry, and it takes the place of a retry still waiting.

A scheduled job's waits are counted from the run's scheduled time: with
`backoff` 60, 300, attempt 2 may start a minute after it and attempt 3 six
minutes after it. A one-off job's waits are counted from its last failure. A
wait that passed while the scheduler was not running is not made up, as a
missed run is not.

**Where a policy comes from**, each filling in what the one above leaves out:

1. the job's own: the `retry` key of an `OWA_SCHEDULED_JOBS` entry or a
   module's `config/jobs.php`, the last argument of `registerJob()`, or the
   last argument of `enqueueJob()`;
2. its command's: a static `retryPolicy()` on the command's controller;
3. the default for its kind (see [Limits](#limits)).

```php
define( 'OWA_SCHEDULED_JOBS', array(
    'refresh-geoip-db' => array( 'retry' => array( 'max_attempts' => 4, 'backoff' => array( 600 ) ) ),
) );
```

A policy that cannot be used (an unknown key, `max_attempts` of 0, an empty
`backoff`) is refused where it is given: the job is not registered, the entry is
skipped with a notice, or `enqueueJob()` returns `false`. The table under [What
runs by default](#what-runs-by-default) and `schedule-status` show each job's
retries in words.

**A run can give up.** A command that meets a failure a retry would meet
again ends the run with no attempts left, whatever the policy says. The
recorded message starts `Gave up, not retried`. A run that used its last
attempt says `No attempts left, not retried`. These give up:

| Command | When |
|---|---|
| Any command | Given arguments it cannot use, or one its `usage()` does not declare. A job's arguments are the same on every attempt. |
| `geoip-update-db` | MaxMind rejects the licence key. |
| `core-update` | The temporary directory cannot be written, files belong to another user, or a download or install failed. The release check retries those itself: the next hourly run, and a failed install 6 hours on. |
| `core-install` | Anything but another install already running. |

## One-off jobs

Some work is queued to run once rather than on a schedule: republishing tracking
bundles after a change that affects several Profiles, or rebuilding a cube after
its retention window was lengthened. These go into the `owa_job_queue` table, and
`schedule-run` drains it after the scheduled jobs, in what is left of the time
budget.

- **A job is claimed with a lease.** If the process running it dies (a fatal
  error, the OOM killer, a reboot), the job is claimed again once its lease
  passes.
- **Failures are retried by the job's [retry policy](#retries).** A job that
  uses up its attempts, or gives up, stays in the queue as `failed`, with its
  error, until you retry or delete it.
- **Duplicates collapse.** A job queued with a key that is already pending
  updates that job instead of adding another, so ten saves in a minute leave one
  job.
- **Finished jobs are pruned** by the `prune-job-queue` job, once they are older
  than the times in [Limits](#limits).
- **Only commands that opt in can be queued.** The web server user can write the
  table, and the drain runs each job as the scheduler's user, so it runs only a
  command whose controller declares `const QUEUEABLE = true;`. OWA's are
  `publish-trackers`, `cube-rebuild`, `core-update` and `core-install`. A job
  naming any other command is marked `failed` without running ("reset-secrets
  cannot be queued."), and `enqueueJob()` refuses to queue one.
- **A queued job takes only the arguments its command declares**, as a
  scheduled job does: one naming any other is recorded as failed and not run.
- **A queued job never runs with `force`.** The argument is dropped before the
  job runs: a forced run as the scheduler's user can install an older release or
  drop partitions that hold data.

`cmd=jobs` lists the queue's counts and its most recent jobs:

<!-- BEGIN GENERATED: cli-jobs -->

| Argument | Description |
|---|---|
| `status=<pending\|running\|failed\|done>` | List only jobs in this state. |
| `limit=<n>` | How many to list. Defaults to 50. |

<!-- END GENERATED: cli-jobs -->

`cmd=jobs-retry` makes a failed job due now, with its attempts cleared:

<!-- BEGIN GENERATED: cli-jobs-retry -->

| Argument | Description |
|---|---|
| `id=<id\|all>` | Required. The job to retry, or all for every failed job. |

<!-- END GENERATED: cli-jobs-retry -->

`cmd=jobs-forget` deletes one job, whatever its state:

<!-- BEGIN GENERATED: cli-jobs-forget -->

| Argument | Description |
|---|---|
| `id=<id>` | Required. The job to delete. |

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

![The System Health screen: scheduler, recurring jobs and job queue](images/v2/scheduled-jobs-system-health.png)

## Commands

The scheduler is driven by two commands. Both are also in the
[[Command Line Interface|v2-Command-Line-Interface]] reference.

### schedule-run

The dispatcher, and the only one that belongs in cron. Besides running what is
due, it takes:

<!-- BEGIN GENERATED: cli-schedule-run -->

| Argument | Description |
|---|---|
| `--dry-run` | Report what would run, and change nothing. |
| `job=<name>` | With --force or --force-release: the job to act on. |
| `--force` | With job=: run the job now, whatever its schedule. |
| `--force-release` | With job=: drop a lock left by a process that died. |
| `--prune-orphans` | Forget the state of jobs that are no longer registered. |

<!-- END GENERATED: cli-schedule-run -->

A tick with nothing to do is **silent** and writes nothing.

### schedule-status

Read-only. It never writes a row, so running it before cron has ever fired
cannot make it look as though cron had fired.

For each job it shows the schedule and **where it came from** (`code`, `config`,
or `config-override`), when it is next due, and how its last run went. It flags a
job whose arguments have changed since its last run, so a change is visible
before it takes effect.

## Why a job is not running

`schedule-status` states two causes at the top of its report, because they stop
every job:

| It reports | Meaning |
|---|---|
| Schema updates are pending | The dispatcher refuses every job but `core-update` until `cmd=core-update-schema` is run. |
| This server does not run the scheduler | Its [[server role\|v2-Server-Roles]] is not `full` or `worker`. |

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

### Pending schema updates stop every job

After deploying a release that changes the schema, the dispatcher runs **no**
jobs, scheduled or queued, until `php cli.php cmd=core-update-schema` has applied the
updates. Cubes are not rebuilt in that time, so reports stop advancing.

The one exception is `core-update`, so that a release fixing a failed update
can still be installed (see [[Automatic Updates|v2-Automatic-Updates]]).

A release that changes only the tracker also asks for `cmd=core-update-schema`, but does not
stop jobs.

### The admin banner

The admin screens warn when the dispatcher has stopped:

| Banner | When |
|---|---|
| **OWA's Job Scheduler is not running.** | No job has ever recorded a run. This is exact, because the dispatcher writes a state row for every registered job on its first tick. The banner shows the crontab line to add. |
| **OWA's Job Scheduler may have stopped.** | It has been silent for longer than the window in [Limits](#limits), which is counted in intervals of the most frequent registered job. With the shipped jobs, that is two hours. The banner says when it last ran. |

## A job does not overlap itself while its lease holds

Each job takes its own lock while it runs. If a job is still working when the
next tick arrives, that tick **skips it**. The occurrence stays unsatisfied, so
the job runs at the first tick after the lock clears.

Locks are per job, so a long cube build never blocks `rotate-partitions`. Two
runs of `cube-rebuild` (scheduled and by hand, say) cannot collide on a cube
either: each takes that cube's lock, and the second skips it.

Each lock carries a **lease**, which is a crash-recovery timeout: if the process
holding it dies, after the lease expires the next tick treats the lock as
abandoned and takes it over. Nothing enforces the lease against a running job,
so a run that outlives its lease without calling `heartbeat()` can overlap the
next one. The lease of `drain-tracker-ingest` is twice its time budget. The
lease of `cube-rebuild` is ten minutes, renewed after each partition, and a
second run skips a cube whose own build lock is held.

The lease is set by the command, from the work it can see, and is **not
configurable**. A command that sets none gets the default in
[Limits](#limits). To clear a stuck lock deliberately:

```bash
/path/to/php cli.php cmd=schedule-run --force-release job=rotate-partitions
```

## Removing a job

Take it out of `OWA_SCHEDULED_JOBS`, or deactivate the module that registered it,
and it stops running immediately.

**Its history is kept.** `schedule-status` lists it under "orphaned", so a job
that vanished because of a typo is visible. Nothing is deleted automatically.
Clear them when you mean to:

```bash
/path/to/php cli.php cmd=schedule-run --prune-orphans
```

Put a job back and it resumes from where it left off. If its stored occurrence is
stale it is due, and runs **once**.

## Turning the whole scheduler off

Remove the `schedule-run` line from crontab. **Reports stop advancing while it
is off.** To stop one job, give it the schedule `off` in `OWA_SCHEDULED_JOBS`.

The scheduler runs on a server whose [[role|v2-Server-Roles]] is `full` or
`worker`. On any other, `cmd=schedule-run` is refused and exits 1, and
`schedule-status` says so at the top of its report.

## Remove old standalone cron lines

If your 1.x installation ran `partition-rotate` or `processEventQueue` from its
own crontab lines, remove them. The job lock does not cover a command you run
yourself, so both would run. 1.x's event queue does not exist in 2.0.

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

The name, command, schedule and params are stated every time. `$command` is not
defaulted to `$name`. The description is a sentence or two for an
administrator: the System Health screen shows it, and it becomes the job's entry
in the generated table on this page.

For a daily or frequent job, use `Cron::dailySpreadFor()` or
`Cron::minutelySpreadFor( $seed, $minutes )` (where `$minutes` divides 60) rather
than a fixed time, so installations sharing a database server do not all start
at once.

A job **is** a CLI command, so anything scheduled can be run by hand with the
same name and produce the same output. The dispatcher applies the command's own
capability check.

Two rules for anything you register:

- It must be **convergent** (see above).
- If it is loop-shaped and long-running, call `$this->heartbeat()` every so often
  to extend its lock. The dispatcher runs your job in-process and cannot do this
  for you. `heartbeat()` does nothing when the command is run by hand.

To report an outcome rather than silently succeeding:

```php
return $this->refuse( 'nothing to do, and here is why' );   // declined; occurrence consumed
return $this->fail( 'it went wrong' );                      // failed; retried by the retry policy; exit code 1
return $this->fail( 'the key was rejected', true );         // failed, gave up: not retried; exit code 1
return $this->usageError( 'from= takes yyyymmdd' );          // failed, gave up; exit code 2
```

Give up (`fail( $msg, true )`) only for a failure the command can name that a
retry would meet again: a rejected credential, a required setting missing, the
thing it works on deleted. Anything else is retried. A transient failure called
final loses the run, while a permanent one called transient costs only the
policy's attempts.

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
"my-command": it cannot be queued.`, and queues nothing. Declare it only on a
command that is safe to run with any arguments its `usage()` accepts: whoever can
write the job table chooses them. The fifth argument is the job's own [retry
policy](#retries); a command declares its default with a static `retryPolicy()`
on its controller, and a fixed lock lease as `const JOB_LEASE`.

## See also

- [[Command Line Interface|v2-Command-Line-Interface]]
- [[Reporting Cubes|v2-Reporting-Cubes]]
- [[Custom Dimensions|v2-Custom-Dimensions]]
- [[Upgrading from 1.x|Upgrading-from-1.x]]
