It is possible to update an existing OWA instance in just a few steps, however you will need access to the filesystem of the server where OWA is running.

##  Pre-Update Steps

- Take a snapshot/backup of your database just in case the update fails and you need to roll back to your prior version.
- Delete your <code>/path/to/owa/owa-data/caches</code> directory.

## Updating From a Release Tarball

Follow these steps to update your instance:

- Download the [fully packaged release tarball](https://github.com/Open-Web-Analytics/Open-Web-Analytics/releases)
- Unpack the tarball and replace all of your current OWA files with the new ones. 
- Check to see if any database updates are required by opening a web browser and navigating to your OWA dashboard at `http://yourdomain/path/to/owa`. 
- If database updates are required OWA will prompt you to do apply those updates via the browser or tell you to run the update command using OWA's [command line interface (CLI)](Command-Line-Interface-(CLI)).

## Updating from Github

If you installed OWA using Git, you can easily keep our installation up to date using the following steps:

- `cd` into the directory where OWA is installed.
- `git pull` - this updates your install with any new source files 
- `composer update` - this updates any php dependancies
- `npm update` - this updates any node dependancies
- `npm run build` - this rebuilds the Javascript and asset packages
- Check to see if any database updates are required by opening a web browser and navigating to your OWA dashboard at `http://yourdomain/path/to/owa`. If database updates are required, OWA will prompt you to do apply those updates or tell you to run the `update` command using OWA's [Command Line Interface (CLI)].

== Applying Database Updates from the Command Line Interface ==

When updating OWA (or any third party modules) from a prior version, the update may require changes be made to OWA's database schema. Because the time to apply updates to database tables vary by the size of the database, it is sometimes not possible to perform these updates via the browser interface.

Instead, all database updates can be applied via OWA's command line interface (CLI). This requires that you have access to run PHP scripts in your server command shell. 

To apply database updates via the CLI, run the following in the command shell on your server:

<PRE>
/path/to/php5 /path/to/owa/cli.php cmd=update
</PRE>

See the documentation for the [[Command Line Interface (CLI)|update command]] for more options.