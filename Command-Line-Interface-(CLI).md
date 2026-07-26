OWA has a command line interface (CLI) that allows administrators to perform certain commands from the server's shell instead of via the web.

## A Note About Security

The CLI interface relies on the security of your filesystem for access control so be sure that only authorized system users have access to read, write and execute this file. See [[File System Permissions|File-System-Permissions]] for more info on how to secure your OWA installation.

## Invoking the CLI

The CLI is invoked as a PHP script on the command line. Arguments are passed name/value pairs. The argument <code>cmd</code> must be present and contain a valid command name.

```bash
/path/to/php /path/to/owa/cli.php cmd=command_name arg1=bar
```

## Commands

The CLI can be used to perform multiple tasks using the commands outlines below.

### update

```bash
/path/to/php cli.php cmd=update
```

This command is used to apply the latest database schema updates to OWA when you move from one version of the code to another. Running the command with no arguments will apply any pending updates that have not already been applied. However several additional arguments are available that provide fine grain control over which updates to apply.

#### Arguments ####

|Argument          | Description |
|------------------|-------------|
|`listpending`     | Lists the updates that need to be applied but does ''not'' apply them.|
|`apply`           | Applies a specific update package. Takes a concatenated string consisting of a module name and sequence number of the update that you want to apply (e.g. `apply=base.006`).|
|`rollback`        | Un-applies a specific update package. Takes a concatenated string consisting of a module name and sequence number of the update that you want to rolback (e.g. `rollback=base.006`).|
|`--force`         | Optional. This optional flag will force OWA to apply the update even if it thinks i's already applied.|

### add-site

```bash
/path/to/php cli.php cmd=add-site
```

This command is used to add a new tracked site to OWA.

#### Arguments

|Argument          | Description |
|------------------|-------------|
| `domain`       | **Required.** The fully qualified domain name (including the protocol). e.g. `http://some.domain.com` |
| `name`         | A label for the name of your website. |
| `description`  | A brief description of the site useful for notes. |
| `site_family`  | An arbitrary tag for grouping websites in the UI. |

### flush-cache

```bash
/path/to/php cli.php cmd=flush-cache
```

Flushes the persistent object cache. This is important to do after updates. Also more important to do this regularly if you are using OWA's file based object cache.

### processEventQueue

```bash
/path/to/php cli.php cmd=processEventQueue
```

This command is used to process OWA's event queue. See [[Event processing|Event-Queueing]] for more info on why one would need to use this.

#### Arguments

|Argument          | Description |
|------------------|-------------|
|`source`          | Optional. The type of event queue to read from. Supported values are: `file`, `database`|
|`destination`     | Optional. The type of event queue to place any new events that are created as a result of processing the source queue. Supported values are: `file` , `database`|

The `source` and `destination` arguments are typically used in situations where there are multiple OWA servers logging events that need to process events from a local queue but deposit second order events in a shared queue on another machine. See [[Deployment]] and [[Event processing|Event-Queueing]] for more info.  

### flush-processed-events

```bash
/path/to/php cli.php cmd=flush-processed-events
```

Removes events that have already been processed from the event queue.

### prune-event-queue-archives

```bash
/path/to/php cli.php cmd=prune-event-queue-archives
```

Prunes archived event queue files/records older than a given interval.

#### Arguments

|Argument          | Description |
|------------------|-------------|
|`queues`          | Optional. A comma separated list of queues to prune. Defaults to all queues registered by modules.|
|`interval`        | Optional. The age interval beyond which archives should be pruned.|

### install

```bash
/path/to/php cli.php cmd=install
```

This command will install OWA by applying the database schema, creating the admin user, and adding a tracked web site to the site roster. You must create OWA's [[configuration]] file manually before running this command. This command will create an admin user with the user name ''admin'' and a password that is equal to the database password that you define in your configuration file.  

#### Arguments

|Argument          | Description |
|------------------|-------------|
|`domain`          | Required. This is the domain of the first web site that you want to track.|
|`email_address`   | Required. This is the email address of the admin user. This is used in password recovery.|

### install-module

```bash
/path/to/php cli.php cmd=install-module
```

This command will install and active a module. If the module has database tables those will be created if they do not already exist.

#### Arguments

|Argument          | Description |
|------------------|-------------|
|`module`          | Required. This is name of the module that you wish to install. |

### activate

```bash
/path/to/php cli.php cmd=activate module=some_module
```

Activates an installed module.

#### Arguments

|Argument          | Description |
|------------------|-------------|
|`module`          | Required. The name of the module to activate. |

### deactivate

```bash
/path/to/php cli.php cmd=deactivate module=some_module
```

Deactivates an active module.

#### Arguments

|Argument          | Description |
|------------------|-------------|
|`module`          | Required. The name of the module to deactivate. |

### change-password
```bash
/path/to/php cli.php cmd=change-password user=some_user_id password=yournewpasword
```

This command is used to change a user's password.
#### Arguments

|Argument          | Description |
|------------------|-------------|
|`user`            | Required. The user id of the user whose password needs to be changed.|
|`password`        | Required. The new password.|

### update-referral

```bash
/path/to/php cli.php cmd=update-referral
```

This command will redrawn all of the referring URL tracked by OWA in order ot update there title and snippet attributes. Note. This could be a lot of URLs so be sure not to run this too frequently.

#### Arguments

|Argument          | Description |
|------------------|-------------|
|`ref`             |Optional. The owa_referer::id that needs updating.

### update-document

```bash
/path/to/php cli.php cmd=update-document
```

Re-crawls tracked document (page) URLs to refresh their title and snippet attributes. As with `update-referral`, this can touch a large number of URLs, so avoid running it too frequently.

#### Arguments

|Argument          | Description |
|------------------|-------------|
|`doc`             |Optional. The id of the specific document that needs updating.|

### reset-secrets
```bash
/path/to/php cli.php cmd=reset-secrets
```

This command will regenerate the strings for the secrets contained in your config file (e.g. OWA_AUTH_KEY, OWA_AUTH_SALT, etc.)

## Registering New Commands

Modules can register their own CLI commands by using the <code>registerCliCommand</code> method. This method take a command name as well as a controller module/class string (e.g. base.foo). For example, to register new command add the follwing to your module's constructor:

```php
$this->registerCliCommand('mycommand', 'mymodule.mycontroller');
```