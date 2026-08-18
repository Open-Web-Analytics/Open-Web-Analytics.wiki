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