It is possible to update an existing OWA instance in just a few steps, however you will need access to the filesystem of the server where OWA is running.

##  Pre-Update Steps

- Take a snapshot/backup of your database just in case the update fails and you need to roll back to your prior version.
- Delete your `/path/to/owa/owa-data/caches/1` directory if it exists.

## Updating From a Release Tarball

Follow these steps to update your instance:

- Download the latest [fully packaged release tarball](https://github.com/Open-Web-Analytics/Open-Web-Analytics/releases)
- Unpack the tarball and replace all of your current OWA files with the new ones. 
- Check to see if any database updates are required by opening a web browser and navigating to your OWA dashboard at `http://yourdomain/path/to/owa`. 
- If database updates are required OWA will prompt you to do apply those updates via the browser or tell you to run the update command using OWA's [[Command Line Interface (CLI)]].

## Updating from Github

If you installed OWA using Git, you can easily keep our installation up to date using the following steps:

- `cd` into the directory where OWA is installed.
- `git pull` - this updates your install with any new source files 
- `composer update` - this updates any php dependancies
- `npm update` - this updates any node dependancies
- `npm run build` - this rebuilds the Javascript and asset packages
- Check to see if any database updates are required by opening a web browser and navigating to your OWA dashboard at `http://yourdomain/path/to/owa`. If database updates are required, OWA will prompt you to do apply those updates or tell you to run the `update` command using OWA's [[Command Line Interface (CLI)]].

## After Updating to 1.13.0

**1. Report URLs have changed.** Most reports are now [[report definitions|Report-Definitions]] rather than one controller each, and they are reached through a single action with a report id:

```
before:  index.php?do=base.reportPages&siteId=...
now:     index.php?do=base.report&reportId=pages&siteId=...
```

**There is no redirect from the old form** — an old link answers 404. Links inside OWA are already correct, so this only affects links kept outside it: bookmarks, dashboards, emailed links, anything embedding a report URL. The available report ids are the filenames in `modules/Base/reports/`.

Eight detail reports whose parent report already showed the same breakdown were retired, along with the transaction detail report. Those ids answer 404 rather than redirecting to anything.

**2. Your goals are now goal events.** Goals were twenty numbered slots per site; they are rows now, with names and conditions. `cmd=update` migrates existing goals into the new tables — there is nothing to do by hand.

The numbered metrics (`goal1Completions`, `goal2Completions` and so on) still exist and still work, and a goal event keeps its number so those metrics keep resolving. See [[Conversion Tracking|Conversion-Tracking]].

**3. `cmd=activate` now installs a module.** It creates the module's tables and records its schema version — what the Modules settings screen's Activate control has always done. Previously the command only set the active flag, which left a module switched on with no tables and nothing reporting it.

If you have ever enabled a module from the command line, check it:

```bash
/path/to/php cli.php cmd=instance-info
```

A module in that state is listed as *"active, but never installed"*. Running `cmd=activate module=<name>` on it repairs it, and is safe to run on a module that is already installed.

`cmd=install-module` is deprecated in favour of `activate`. It still works and is removed in 2.0.

**Your site ids do not change.** A site's identity is minted rather than derived from its domain from this version, so one domain can be measured by more than one Profile — but no update rewrites existing values. Tracking code already deployed keeps working.

**Check the result.** `cmd=instance-info` is new in this release and reports the environment, module and schema state, the scheduler, partitioning, data freshness, queue depth and what the instance holds, in one pass. See [[Keeping an Install Healthy|Keeping-An-Install-Healthy]].

## After Updating to 1.12.0

**1. Check the site id in your tracking code.** OWA now refuses tracking events naming a site it does not have. An unregistered site id could never be reported on anyway — reporting is entered through a site — so anything recorded under one was invisible from the moment it was written.

Nothing to do if your tracking code carries a real site id. If it carries the documentation placeholder, a truncated value, or the id of a site you have since deleted, that traffic stops being recorded and the reason is written to the error log:

```
Not logging event: site id "your_site_id" is not registered on this installation.
```

Your site id is the Tracking ID on the Observation Profile's own screen — pick the Profile from the site control at the top of the admin interface. See [[Troubleshooting]].

**2. Convert your dimension ids, when it suits you.** Dimension ids are derived from content and were 32-bit, which collides at ordinary scale: the first collision arrives at a median of about 96,000 distinct values, and two pages sharing an id are merged in every report that touches them. They are 63-bit from this version.

A new installation is created that way. An existing one keeps deriving 32-bit ids until you convert it, so its data stays internally consistent in the meantime and there is no hurry. `cmd=update` records that state; the conversion clears it at the end.

**Prepare first — it makes the conversion much smaller.** The cost is driven by how many fact rows have to be touched, so partition your fact tables before converting, and then drop any history you do not report on. Every row removed beforehand is a row the conversion never has to rewrite or scan, and dropping from a partitioned table is a metadata operation rather than a mass delete:

```bash
/path/to/php cli.php cmd=partition-init                       # partition first
/path/to/php cli.php cmd=partition-drop older-than=24months   # then prune, if it suits you
/path/to/php cli.php cmd=rederive-dimension-ids --dry-run
/path/to/php cli.php cmd=rederive-dimension-ids
```

Run it in a window you choose. It copies each dimension row to its new id, repoints every fact key at the copy, and only then removes the original, so both ids resolve throughout and reports run against a half-converted table still resolve every dimension. The fact-key rewrite is scoped to one partition at a time, so locks stay short and every partition except the current month is data nothing is writing to.

It is resumable: a run that is killed part way can simply be run again.

**Partition your fact tables first — this is a prerequisite, not a tuning tip.** The fact-key rewrite is issued one partition at a time, so on a partitioned table each statement is bounded and holds a short lock. On an unpartitioned table it becomes one statement per key column across the whole table: a single lock held for as long as it takes to rewrite every fact row you have, while your tracker is still writing. There is no hurry to convert ids, so partition first and convert afterwards.

**Check your storage headroom before you start.** The work is dominated by disk I/O rather than CPU. On an installation of roughly 136,000 dimension ids and 2.5 million fact rows across nine partitioned tables, on storage sustaining 3,000 IOPS, the whole conversion took about **eight minutes**. Because it is I/O-bound, sustained IOPS decides the duration — so on burstable volumes, check your headroom has not been spent.

See [[Converting Dimension Ids|Converting-Dimension-Ids]] for preparation, timing, and what the conversion deliberately leaves behind.

## After Updating to 1.11.0

Two steps that earlier versions did not need.

**1. Add the job scheduler's cron entry.** OWA now runs its periodic maintenance from scheduled jobs, dispatched by one cron entry:

```bash
* * * * * cd /path/to/owa && php cli.php cmd=schedule-run
```

Nothing periodic runs without it. OWA reminds you at the top of every admin page until it is in place. See [[Scheduled Jobs|Scheduled-Jobs]].

**2. Decide when to partition your fact tables.** New installations are partitioned by date automatically. An existing installation is deliberately **not** converted during the update, because converting rewrites every fact table with writes blocked, and that is something you should schedule rather than have fire during an upgrade.

Until you convert, the `rotate-partitions` job refuses with "no fact table is partitioned". That is the expected state, not a fault. Convert in a maintenance window when it suits you:

```bash
/path/to/php cli.php cmd=partition-init --dry-run
/path/to/php cli.php cmd=partition-init
```

Budget roughly five seconds per million rows, per table. See [[Partitioning Fact Tables|Partitioning-Fact-Tables]].

## Applying Database Updates from the Command Line Interface

When updating OWA (or any third party modules) from a prior version, the update may require changes be made to OWA's database schema. Because the time to apply updates to database tables vary by the size of the database, it is sometimes not possible to perform these updates via the browser interface.

Instead, all database updates can be applied via OWA's command line interface (CLI). This requires that you have access to run PHP scripts in your server command shell. 

To apply database updates via the CLI, run the following in the command shell on your server:

```bash
/path/to/php /path/to/owa/cli.php cmd=update
```

See the documentation for the [[Command Line Interface (CLI)]] update command.