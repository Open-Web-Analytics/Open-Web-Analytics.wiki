> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Configuration]].

OWA reads its configuration from two places: `owa-config.php` in OWA's directory, and the `owa_setting` table. Every setting, its default, its constant and the screen that changes it are listed on [[Settings|v2-Settings]].

## How a value is decided

For each setting, the first of these that has a value wins:

| | Source | Changed by |
|---|---|---|
| 1 | A **constant** in `owa-config.php`, such as `OWA_TIMEZONE` | Editing the file |
| 2 | A **stored value** in `owa_setting`, at the Profile, Property or install level | A settings screen, or code that persists it |
| 3 | The **default** a module declares | Code |

**A constant wins over the database.** While a constant governs a setting, nothing is stored for it and its field on a settings screen is read-only and names the constant. Remove the constant and the stored value, if there is one, applies again.

Settings marked **config only** on [[Settings|v2-Settings]] are never stored. A screen does not show them, and a constant in `owa-config.php` is the only way to change them: see [Setting a config-only setting](#setting-a-config-only-setting).

## owa-config.php

The install wizard writes it from `owa-config-dist.php`, with the database details, the public URL, four new random keys and salts, and a random `OWA_SECRET`. You can also write it yourself by copying `owa-config-dist.php`: the wizard then skips its database screen, and `cmd=core-install` requires it. On a new installation `cmd=core-install` writes a random `OWA_SECRET` into it where it has none or the example one. The wizard never overwrites an existing file.

`owa-config-dist.php` documents every constant it shows. The `.htaccess` OWA ships denies web access to the file.

### What a server needs

| Constant | Needed on |
|---|---|
| `OWA_DB_HOST`, `OWA_DB_NAME`, `OWA_DB_USER`, `OWA_DB_PASSWORD` | Every server but a collector |
| `OWA_DB_PORT` | Optional. 3306 by default |
| `OWA_DB_TYPE` | Optional. `mysql` uses `pdo_mysql` where it is loaded and `mysqli` otherwise. `pdo_mysql` or `mysqli` pins one |
| `OWA_NONCE_KEY`, `OWA_NONCE_SALT`, `OWA_AUTH_KEY`, `OWA_AUTH_SALT` | Every server but a collector. See [Keys and salts](#keys-and-salts) |
| `OWA_SECRET` | Every server. See [OWA_SECRET](#owa_secret) |
| `OWA_PUBLIC_URL` | Every server but a collector. The URL of OWA's directory, ending in a slash. Links, mail, tracking bundles and REST API requests are built from it |

A server missing a required one answers every request with HTTP 503 and writes one line to the error log naming it. A collector needs `OWA_SERVER_ROLE` and a queue instead; see [[Server Roles|v2-Server-Roles]].

### Constants you may want

| Constant | Default | What it does |
|---|---|---|
| `OWA_TIMEZONE` | `America/Los_Angeles` | The zone each event's calendar day is worked out in. Set it before any data arrives: **a change is not retroactive**. Any PHP timezone identifier, `UTC` included; an unknown one is ignored |
| `OWA_DATA_DIR` | `owa-data/` in OWA's directory | Where OWA keeps its error log and the file queue's inbox (`logs/`), the file queue (`queue/`), automatic updates' downloads, GeoIP data, and in `conf/` the overrides of `conf/` files and downloaded user-agent patterns. See [[File System Permissions\|v2-File-System-Permissions#the-data-directory]] |
| `OWA_TRACKING_URL` | The public URL | Where browsers send beacons, such as a collector |
| `OWA_ASSETS_URL` | The public URL followed by `public/` | Where the built files and tracking bundles are served from, such as a CDN |
| `OWA_DEBUG` | Off | `true` writes debug lines to the error log, sends PHP's own errors there, and has the tracker log to the browser console. See [[Troubleshooting\|v2-Troubleshooting#debug-logging]] |
| `OWA_SCHEDULED_JOBS` | — | Retunes, adds or turns off scheduled jobs. See [[Scheduled Jobs\|v2-Scheduled-Jobs]] |
| `OWA_SERVER_ROLE` | `full` | What this server serves. See [[Server Roles\|v2-Server-Roles]] |
| `OWA_QUEUE_TRACKING_EVENTS` | Off | Queue every beacon for the scheduler instead of writing it as it arrives |
| `OWA_DB_SQL_MODE` | `STRICT_ALL_TABLES` | The session `sql_mode` |
| `OWA_LOCALE` | English | The language of the user interface |

Changing `OWA_PUBLIC_URL`, `OWA_TRACKING_URL`, `OWA_ASSETS_URL` or `OWA_DEBUG` changes what each tracking bundle holds. Run `php cli.php cmd=publish-trackers` afterwards. See [[Tracking Tag|v2-Tracking-Tag#how-bundles-are-published]].

Every constant, with the setting it governs, is on [[Settings|v2-Settings]].

### Keys and salts

| Constant | Used for |
|---|---|
| `OWA_NONCE_KEY`, `OWA_NONCE_SALT` | Form nonces, and the tokens a heatmap link carries |
| `OWA_AUTH_KEY`, `OWA_AUTH_SALT` | Sign-in sessions and application passwords |

The wizard generates them. Keep them secret. Each must be a random string of at least 32 characters: a server with a database answers every web request, beacons included, with HTTP 503 while one is empty, shorter or still the example value from `owa-config-dist.php`. CLI commands run and print a warning. To replace all four, leaving `OWA_SECRET` as it is:

```bash
php cli.php cmd=reset-secrets
```

**Every application password stops working, and every user is signed out.** See [[Command Line Interface|v2-Command-Line-Interface#reset-secrets]].

### OWA_SECRET

The key the names of this server's private files are made from: its error log, `errors_<hash>.txt` in the data directory's `logs/`, and the file queue's inbox files. `<hash>` is an HMAC of `OWA_SECRET`, so the names cannot be guessed without it.

The wizard and `cmd=core-install` generate it, and the upgrade from 1.x adds one (see [[Upgrading from 1.x|Upgrading-from-1.x]]). `cmd=reset-secrets` never changes it. Each server has its own, collectors included.

It must be a random string of at least 32 characters. A server without one answers every request with HTTP 503, CLI commands included; on a server with a database, from the upgrade's update 106 on. One that is empty, shorter or the example value from `owa-config-dist.php` gets HTTP 503 on every web request, beacons included, and CLI commands print a warning. This prints a value to use:

```bash
php -r "echo bin2hex(random_bytes(32)), PHP_EOL;"
```

A new value gives the files new names. Errors logged under the old name stay in the old file, which **System health** lists until you delete it. The file queue takes in inbox files under any name.

### Setting a config-only setting

`owa-config.php` defines constants and nothing else. A config-only setting is changed through its constant, named on [[Settings|v2-Settings]]; the roles' capabilities through `OWA_ROLE_CAPABILITIES`:

```php
// Send mail through an SMTP server instead of PHP's mail().
define( 'OWA_MAILER_USE_SMTP', true );
define( 'OWA_MAILER_HOST', 'smtp.example.com' );
define( 'OWA_MAILER_PORT', 587 );
define( 'OWA_MAILER_SMTP_AUTH', true );
define( 'OWA_MAILER_USERNAME', 'owa@example.com' );
define( 'OWA_MAILER_PASSWORD', '<password>' );
define( 'OWA_MAILER_FROM', 'owa@example.com' );

// Write OWA's log somewhere other than owa-data/logs/.
define( 'OWA_ERROR_LOG_FILE', '/var/log/owa/owa.log' );

// Let the analyst role build custom reports.
define( 'OWA_ROLE_CAPABILITIES', [ 'analyst' => [ 'edit_reports' ] ] );
```

See [[User Permissions|v2-User-Permissions#changing-roles-and-capabilities]] for `OWA_ROLE_CAPABILITIES`.

### A file that uses `$this`

A file that uses `$this` outside a comment is **not read**, and OWA refuses everything until it is changed:

| Request | Answer |
|---|---|
| A web page, REST, the installer | HTTP 503, `This server is not configured correctly. Its error log says what is missing.` |
| `cli.php` | The message on stderr, exit code 1 |
| `log.php` | The beacon is answered and dropped |

For a web request or `log.php` the message is also written to PHP's error log. It starts `owa-config.php is not read: it uses $this, which it cannot. Change these lines, then try again.` Each use then gets one sentence naming its line, without its values:

| Use | Sentence |
|---|---|
| A setting with a constant | `owa-config.php line 12: $this->set( 'base', 'mailer-host', … ). Replace it with define( 'OWA_MAILER_HOST', … );` |
| A setting a screen changes | `… Remove it and set the value on its settings screen.` |
| Anything else | `… OWA has no constant for this; remove it.` |
| `addCapabilityToRole()` | The `OWA_ROLE_CAPABILITIES` define that replaces it. More than one becomes one line: `Define OWA_ROLE_CAPABILITIES once, with every grant: …` |

## Where stored settings live

Every stored value is one row of `owa_setting`: a module, a key, a value, and the level it applies at (`install`, `property` or `profile`, with that Property's or Profile's id). A value set at one level applies to every level below it unless overridden there. See [[Settings|v2-Settings#how-a-value-is-inherited]].

Each module declares its settings: the default, whether it can be stored, and the levels it can be stored at. A setting not declared storable is never read from the database. See [[Settings API|v2-Settings-API]] for declaring settings and reading them in code.

## Changes from 1.x

- `$this->set()` and `$this->addCapabilityToRole()`, which 1.x allowed in `owa-config.php`, stop OWA. See [A file that uses `$this`](#a-file-that-uses-this).
- 1.x kept every install-wide setting in one serialized row of `owa_configuration` and each Profile's in `owa_site.settings`. The upgrade moves both into `owa_setting` and drops `owa_configuration`. See [[Upgrading from 1.x|Upgrading-from-1.x]].

| 1.x constant | In 2.0 |
|---|---|
| `OWA_ERROR_HANDLER`, `OWA_LOG_PHP_ERRORS` | Not read. Set `OWA_DEBUG` to `true`: it also sends PHP's own errors to OWA's error log |
| `OWA_CACHE_OBJECTS`, `OWA_CACHE_DIR` | Not read. 2.0 has no object cache beyond the request |
| `OWA_SCHEDULER_ENABLED` | Not read. The server role decides; remove the cron line to stop the scheduler |
| `OWA_QUEUE_EVENTS` | Still read while `OWA_QUEUE_TRACKING_EVENTS` is not set. Rename it |
| `OWA_USE_STATIC_CONFIG_ONLY` | Not read. Set `OWA_SERVER_ROLE` to `collector` for a server that only receives beacons |
| `OWA_REMOTE_EVENT_QUEUE_ENDPOINT` | Not read. Collectors queue to AWS SQS; see [[Server Roles\|v2-Server-Roles]] |

`php cli.php cmd=server-check` and the **System health** screen name `OWA_ERROR_HANDLER`, `OWA_LOG_PHP_ERRORS`, `OWA_QUEUE_EVENTS`, `OWA_USE_STATIC_CONFIG_ONLY` and `OWA_SCHEDULER_ENABLED` when the file still defines them. They do not mention the cache constants or `OWA_REMOTE_EVENT_QUEUE_ENDPOINT`.
