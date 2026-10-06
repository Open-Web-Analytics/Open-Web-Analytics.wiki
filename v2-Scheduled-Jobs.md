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

| Job | Runs | Schedule | What it does |
|---|---|---|---|
| `apply-custom-dimensions` | `custom-dimension-apply` | every 15 minutes, at an offset each install derives for itself | Adds the columns for newly registered custom dimensions to the reporting cubes -- a table rebuild too slow for the request that registered them. With nothing pending it is one quick read. |
| `drain-tracker-ingest` | `drain-tracker-ingest scheduled=1` | every minute | Ingests the beacons waiting in the tracker-ingest queue -- every beacon when queueing is on, and any whose write failed and is waiting to be retried. A minute with nothing waiting costs a few file checks. |
| `fetch-notifications` | `fetch-notifications` | daily, at a time each install derives for itself | Fetches OWA's release announcements for the notifications bell, once a day. |
| `prune-job-queue` | `jobs-prune` | daily, at a time each install derives for itself | Deletes finished one-off jobs from the job queue: done ones after 7 days, failed ones after 30. |
| `rebuild-cube` | `cube-rebuild` | every 5 minutes, at an offset each install derives for itself | Builds each Property's reporting cube from new events, so reports are at most a few minutes behind. Skips the days that have not changed. |
| `replay-tracker-ingest` | `tracker-ingest-replay scheduled=1` | daily, at a time each install derives for itself | Gives each beacon in the tracker-ingest dead-letter queue one more try, once: one that failed during an outage longer than the retries gets ingested after all. One already replayed stays for cmd=tracker-ingest-replay. |
| `rotate-partitions` | `partition-rotate` | daily, at a time each install derives for itself | Keeps the event and reporting tables partitioned ahead of the calendar, and merges old periods so the tables stay within the server's open-file limit. Deletes nothing unless told to keep less history (raw_retention_months, and cube_retention_months per Property). |

<!-- END GENERATED: jobs -->

The table is produced from the job registrations by
`php cli.php cmd=schedule-status format=markdown`. Run that on your own
installation to see its exact minutes (see the next section).

### Spread schedules

Most daily and frequent jobs do not run on a fixed minute. Each installation
derives its own minute (and, for daily jobs, its own hour) from a seed that is
stable for that installation and includes the job's name, and keeps it:

- **Daily** jobs run once a day at a derived hour and minute, not at midnight.
  Several OWA installations often share one database server, and
  `fetch-notifications` calls a public endpoint that is rate limited per IP.
- **Every-N-minute** jobs (the cube build every 5, custom-dimension columns every
  15) run at a derived offset, for example `3,8,13,…` rather than `0,5,10,…`.

Because the minute is derived from the installation, `schedule-status` on your
install is the authority for when a job next runs.

### What the default jobs do not do

- **Nothing is deleted by default.** `rotate-partitions` keeps the event tables
  partitioned ahead of the calendar and merges old periods. It deletes data only
  when the Data Retention settings (`raw_retention_months`, and
  `cube_retention_months` per Property) say to keep less than everything. It no
  longer takes a `keep=` argument; a job configured with one is refused. See
  [[Upgrading from 1.x|Upgrading-from-1.x#retention]].
- **The visitor store's expiry is not a separate job.** `partition-rotate`
  deletes a visitor-store row once that visitor was last seen more than 14 months
  ago **and** no event of theirs is left in raw. This rule is fixed and is not
  governed by the retention settings.
- **Tracking bundles are not rebuilt on a schedule.** Saving a Profile publishes
  its bundle at once. A change that affects several Profiles queues a one-off
  `publish-trackers` job (see [One-off jobs](#one-off-jobs)), and a release with a
  new tracker republishes bundles when its update is applied with `cmd=update`.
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
        'command'  => 'update-ua-regexes',
        'schedule' => '@monthly',
    ),
) );
```

Turning a built-in job off is a schedule like any other:

```php
'fetch-notifications' => array( 'schedule' => 'off' ),
```

Three keys, all optional on an existing job:

| key | meaning |
|---|---|
| `command` | the CLI command to run. Required for a job OWA does not register itself. |
| `schedule` | a cron expression, an `@` alias, or `off`. Required for a new job. |
| `params` | arguments passed to the command, exactly as on the command line. |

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

| case | what happens |
|---|---|
| `command` names something unregistered | refused, named in a notice; other jobs run |
| `command` is `install`, `update` or `reset-secrets` | refused. These re-run schema installation, change the schema underneath the running process, or rewrite `owa-config.php`. Checked against the *command*, so a different job name cannot get one past. |
| `schedule` cannot be parsed | that job never runs, and is **never** given a default |
| new entry missing `command` or `schedule` | refused, named |
| `schedule` is `off` | still registered and still listed, never due |

`cmd=schedule-status` shows each of these against the job it affects.

## Schedules

Standard five-field cron expressions, plus the usual shorthands:

| | |
|---|---|
| `@hourly` | `0 * * * *` |
| `@daily` / `@midnight` | `0 0 * * *` |
| `@weekly` | `0 0 * * 0` |
| `@monthly` | `0 0 1 * *` |
| `@yearly` / `@annually` | `0 0 1 1 *` |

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

One `schedule-run` tick starts new jobs for up to **240 seconds**. The budget is
checked before each job starts, never during one. Jobs still due when it runs out
stay due and start at the next tick.

## One-off jobs

Some work is queued to run once rather than on a schedule: republishing tracking
bundles after a change that affects several Profiles, or rebuilding a cube after
its retention window was lengthened. These go into the `owa_job_queue` table, and
`schedule-run` drains it after the scheduled jobs, in what is left of the time
budget.

- **A job is claimed with a lease.** If the process running it dies (a fatal
  error, the OOM killer, a reboot), the job is claimed again once its lease
  passes.
- **Failures are retried with back-off.** By default a job gets 3 attempts,
  waiting 1, 5 and then 15 minutes. A job that uses up its attempts stays in the
  queue as `failed`, with its error, until you retry or delete it.
- **Duplicates collapse.** A job queued with a key that is already pending
  updates that job instead of adding another, so ten saves in a minute leave one
  job.
- **Finished jobs are pruned** by the `prune-job-queue` job: done jobs after 7
  days, failed ones after 30.

Commands:

```bash
php cli.php cmd=jobs                       # counts, and the 50 most recent jobs
php cli.php cmd=jobs status=failed         # pending | running | failed | done
php cli.php cmd=jobs-retry id=<id>         # make a failed job due now, attempts cleared
php cli.php cmd=jobs-retry id=all          # every failed job
php cli.php cmd=jobs-forget id=<id>        # delete one job, whatever its state
php cli.php cmd=jobs-prune                 # prune finished jobs now
```

`cmd=schedule-status` also prints the queue's counts, along with anything the
System Health screen finds wrong with it.

## Commands

The scheduler is driven by two commands. Their full arguments are on
[[Command Line Interface|v2-Command-Line-Interface]].

### schedule-run

The dispatcher, and the only one that belongs in cron. Besides running what is
due, it can run one job now regardless of its schedule (`job=NAME --force`),
report what would run without running it (`--dry-run`), drop a lock left by a
process that died (`--force-release job=NAME`), and forget jobs that are no
longer registered (`--prune-orphans`).

A tick with nothing to do is **silent** and writes nothing.

### schedule-status

Read-only. It never writes a row, so running it before cron has ever fired
cannot make it look as though cron had fired.

For each job it shows the schedule and **where it came from** (`code`, `config`,
or `config-override`), when it is next due, and how its last run went. It flags a
job whose arguments have changed since its last run, so a change is visible
before it takes effect.

## Why a job is not running

`schedule-status` works through the possible causes in order and names the first
that applies:

| it reports | meaning |
|---|---|
| schema updates pending | the dispatcher refuses every job until `cmd=update` is run |
| scheduler disabled | `OWA_SCHEDULER_ENABLED` is false |
| job disabled | its schedule is `off` |
| orphaned | no longer registered; kept only for its history |
| running now | a lock is held, since when |
| lock past its lease | the run holding it died; how to clear it |
| did not finish | the process was killed mid-run: a fatal error or the OOM killer |
| failing since… | with the recorded reason; it is retried each tick |
| refused | the job declined to act, and why |
| **the dispatcher is not running** | everything else has been excluded. Prints the crontab line to add. |

### Pending schema updates stop every job

After deploying a release that changes the schema, the dispatcher runs **no**
jobs, scheduled or queued, until `php cli.php cmd=update` has applied the
updates. Cubes are not rebuilt in that time, so reports stop advancing.

A release that changes only the tracker also asks for `cmd=update`, but does not
stop jobs.

### The admin banner

The admin screens warn when the dispatcher has stopped:

- **Never run**: no job has ever recorded a run. This is exact, because the
  dispatcher writes a state row for every registered job on its first tick.
- **Stopped**: it has been silent for three intervals of the most frequent
  registered job, but never less than two hours and never more than 40 days.
  With `rebuild-cube` every five minutes, that is two hours.

## Jobs never overlap themselves

Each job takes its own lock while it runs. If a job is still working when the
next tick arrives, that tick **skips it** and never starts a second copy. The
occurrence stays unsatisfied, so the job runs at the first tick after the lock
clears.

Locks are per job, so a long cube build never blocks `rotate-partitions`. Two
runs of `cube-rebuild` (scheduled and by hand, say) cannot collide on a cube
either: each takes that cube's lock, and the second skips it.

Each lock carries a **lease**, which is a crash-recovery timeout: if the process
holding it dies, after the lease expires the next tick treats the lock as
abandoned and takes it over. Nothing enforces the lease against a running job.

The lease is calculated by the command from the work it can see and is **not
configurable**. To clear a stuck lock deliberately:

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

```php
define( 'OWA_SCHEDULER_ENABLED', false );
```

Stops every job without touching crontab, for a migration or an incident.
`schedule-status` says so at the top of its report. **Reports stop advancing
while it is off.**

## Remove old standalone cron lines

If your 1.x installation ran `partition-rotate` or `processEventQueue` from its
own crontab lines, remove them. The job lock does not cover a command you run
yourself, so both would run. 1.x's event queue does not exist in 2.0.

## For developers: registering a job

In a module's `registerJobs()`:

```php
function registerJobs() {

    // registerJob( name, command, schedule, params, description )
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
same name and produce the same output. Every job already has a capability check
and its own tests.

Two rules for anything you register:

- It must be **convergent** (see above).
- If it is loop-shaped and long-running, call `$this->heartbeat()` every so often
  to extend its lock. The dispatcher runs your job in-process and cannot do this
  for you. `heartbeat()` does nothing when the command is run by hand.

To report an outcome rather than silently succeeding:

```php
return $this->refuse( 'nothing to do, and here is why' );   // declined; occurrence consumed
return $this->fail( 'it went wrong' );                      // failed; stays due, retried
```

A command that says nothing is recorded as `ok`.

To queue a command to run once from your own code:

```php
\OWA\Core\CoreAPI::enqueueJob( 'my-command', array( 'site' => $site_id ), 'my-command:' . $site_id );
```

The third argument is the dedupe key. A command can declare its own retry policy
with a static `jobQueuePolicy()` on its controller.

## See also

- [[Command Line Interface|v2-Command-Line-Interface]]
- [[Reporting Cubes|v2-Reporting-Cubes]]
- [[Custom Dimensions|v2-Custom-Dimensions]]
- [[Upgrading from 1.x|Upgrading-from-1.x]]
