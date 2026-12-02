> **This page documents OWA 1.x. It has been superseded by the 2.0 documentation: see [[File System Permissions|File-System-Permissions]].**

Files and directories stored on your server have different permissions that enable users and other programs to read/write/execute the code contained in the files. The following permissions must be in place for OWA to operate correctly.

## Base Directory (/path/to/owa)

The files and directories within OWA's base directory (`/path/to/owa`) require _read_, _write_ and _execute_ permissions for **your** user account.

On a Unix server the most likely permission mode is **0750**. However, depending on your web server/PHP setup a more permissive mode of **0755** may be required.

If your web server or CGI process runs under a different user account, then _read_, _write_, and _execute_ permissions are also required for the group that the web server user account belongs to. Group _write_ privileges for the base directory can be revoked once installation is complete — or even before installation if you are willing to create your `owa-config.php` file manually. However, _write_ privileges must remain in effect for OWA's data directory (see below).

## Data Directory (/path/to/owa/owa-data)

The files and directories within OWA's data directory (`/path/to/owa/owa-data`) require _read_ and _write_ permissions for whatever user account your web server or CGI process is running under.

This includes **`owa-data` itself**, not only the `logs` and `caches` sub-directories
the installer checks. Maintenance commands create their own directories underneath
it — `owa-data/ua-parser` for the user-agent patterns, and the Maxmind module's
database directory — and they are created on first run, after installation.

**NOTE:** If your web server or CGI process is not running as your user account then you will need to assign and grant _write_ permissions to a group that includes the user account that the web server/CGI runs under.

## Configuration File (owa-config.php)

OWA's configuration file `owa-config.php` must be readable by the user account that your web server/CGI runs under.

**NOTE:** If you are running OWA on a server shared by other users you should change the permissions of your `owa-config.php` file to mode **0750** (or even **0700**) so that it is not readable by other users.

## Command Line Interface (cli.php)

OWA's command line interface script `cli.php` should be _readable_ and _executable_ **only** by _your_ user account. Change the permission mode of this file to **0700** to prevent unauthorized access to the CLI in shared server environments.
