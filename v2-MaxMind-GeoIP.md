> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Maxmind GeoIP Module|Maxmind-GeoIP-Module]].

The MaxMind GeoIP module (`maxmind_geoip`, in `modules/MaxmindGeoip/`) resolves each visitor's IP address to a location from a MaxMind GeoLite2 database on your own server. It ships with OWA and is off until activated.

## What it records

Each event gets `country`, `country_code`, `city` and `region` in `owa_event_raw`, reported as the **Country**, **Country Code**, **City** and **Region** dimensions (`country`, `countryCode`, `city`, `stateRegion`). The tracker cannot send these: they come only from the address OWA received.

The lookup is made when the event is ingested: by `log.php`, or by `drain-tracker-ingest` for a queued beacon. Each server that ingests (`full` or `worker`, see [[Server Roles|v2-Server-Roles]]) needs the module active and its own copy of the database. A location is looked up for events ingested while the module is active; earlier events are not looked up again.

An address with no match, or a missing database, leaves the fields empty, which reports show as **(not set)**.

## Setting it up

1. **Get a licence key.** GeoLite2 is free, but MaxMind have required an account and a key for downloads since the end of 2019. Create an account at `https://www.maxmind.com/en/geolite2/signup`, then generate a key under **Manage License Keys** in the account portal. MaxMind show the key once.
2. **Activate the module**: **Settings → Server configuration → Modules**, or

   ```bash
   php cli.php cmd=activate module=maxmind_geoip
   ```

3. **Set the key** on **Settings → Server configuration → GeoIP**, which appears once the module is active, or in `owa-config.php`:

   ```php
   define( 'OWA_MAXMIND_LICENSE_KEY', 'your-key-here' );
   define( 'OWA_MAXMIND_EDITION', 'GeoLite2-City' );
   ```

   A constant wins over a value saved on the screen, and the screen shows its field fixed.
4. **Download the database**:

   ```bash
   php cli.php cmd=geoip-update-db
   ```

From then on, the `refresh-geoip-db` job keeps it current.

The **GeoIP** screen shows whether the database is in place and when it was last updated, whether a key is set, and the command to update it now.

## Settings

> The table below is generated from the code. To change it, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: settings-maxmind_geoip -->

| Setting | Constant | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|---|
| `db_edition` | `OWA_MAXMIND_EDITION` | `GeoLite2-City` | select; one of `GeoLite2-City`, `GeoLite2-Country` | install | database | **Database Edition** — City resolves city, region and country. Country resolves only the country and is a fraction of the size, which is the better trade if your reports never go below country level. Changing this changes which file is downloaded and which one is read, together. |
| `db_license_key` | `OWA_MAXMIND_LICENSE_KEY` | (empty) | text | install | database | **Licence Key** — The GeoLite2 databases are free, but MaxMind stopped allowing anonymous downloads at the end of 2019, so fetching one needs a key. Creating a MaxMind account and a key costs nothing. |
| `lookup_method` | `OWA_MAXMIND_LOOKUP_METHOD` | `city_lite_db` | — | install | database | How locations are resolved: city_lite_db reads the local GeoLite2 database, geoip_city_isp_org_web_service queries the MaxMind web service. |
| `ws_license_key` | `OWA_MAXMIND_WS_LICENSE_KEY` | — | — | install | database | The licence key for the MaxMind web service lookup. Also used to download the database when db_license_key is empty. |
| `ws_user_name` | `OWA_MAXMIND_WS_USER_NAME` | — | — | install | database | The MaxMind account id for the web service lookup. |

<!-- END GENERATED: settings-maxmind_geoip -->

| Edition | Resolves | Size |
|---|---|---|
| `GeoLite2-City` (default) | City, region and country | Large |
| `GeoLite2-Country` | Country only. City and region stay empty | A fraction of City |

The edition decides both which file is downloaded and which file is read. MaxMind's other free database, GeoLite2-ASN, holds no location and is not offered.

## Where the database is kept

`maxmind/` in the data directory, as `<edition>.mmdb`: `owa-data/maxmind/GeoLite2-City.mmdb` by default. `OWA_MAXMIND_DATA_DIR` in `owa-config.php` names another directory:

```php
define( 'OWA_MAXMIND_DATA_DIR', '/var/lib/owa/maxmind/' );
```

The account running `geoip-update-db` must be able to write the directory, and the web server user must be able to read the file. See [[File System Permissions|v2-File-System-Permissions]].

To install the database by hand, on a server that cannot reach MaxMind: download the GeoLite2 City or Country database in MaxMind DB format from your MaxMind account, unpack it, and put the `.mmdb` file in that directory under the edition's name, such as `GeoLite2-City.mmdb`.

## Updating the database

```bash
php cli.php cmd=geoip-update-db
```

> The table below is generated from the code. To change it, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: cli-geoip-update-db -->

| Argument | Description |
|---|---|
| `license-key=<key>` | The licence key. Defaults to the module's db_license_key, then ws_license_key, setting. |
| `edition=<name>` | The edition to download: GeoLite2-City, GeoLite2-Country. Defaults to the one the module reads. |
| `--force` | Download even when the local copy is as new as MaxMind's. |
| `--dry-run` | Report what would be downloaded, and write nothing. |
| `scheduled=1` | Set by the scheduler. Skips quietly without a licence key, counts an already current copy as success, never downloads when MaxMind's update check fails while a local copy exists, and waits a day after a download that did not install. |

<!-- END GENERATED: cli-geoip-update-db -->

Before downloading, the command asks MaxMind when their copy last changed. That check does not count against the account's download limit. When the local copy is as new, it stops with **Already current: MaxMind last changed** … **Nothing downloaded.** The download goes to a temporary file, and the database in place stays readable until the new one is complete.

### The scheduled job

`refresh-geoip-db` runs `geoip-update-db scheduled=1` weekly, at a day and time each install derives for itself, on the servers whose role runs the scheduler. It is registered while the module is active. A scheduled run:

- succeeds without doing anything while no licence key is set;
- downloads when there is no local copy, or when MaxMind's copy is newer;
- fails, without downloading, when MaxMind's update check does not answer and a local copy exists, and the scheduler retries;
- fails when MaxMind rejects the licence key, and is not retried before its next weekly run. Run `geoip-update-db` by hand once the key is fixed;
- after a download that did not install, waits a day before downloading again.

The GeoLite2 licence requires the data to be kept up to date. MaxMind publish updates twice a week. To turn the job off, give it the schedule `off` in `OWA_SCHEDULED_JOBS`; see [[Scheduled Jobs|v2-Scheduled-Jobs]].

## The MaxMind web service

Instead of the local database, the module can query MaxMind's paid GeoIP2 web service on each lookup, set in `owa-config.php`:

```php
define( 'OWA_MAXMIND_LOOKUP_METHOD', 'geoip_city_isp_org_web_service' );
define( 'OWA_MAXMIND_WS_USER_NAME', '123456' );
define( 'OWA_MAXMIND_WS_LICENSE_KEY', 'your-key-here' );
```

The module calls MaxMind's GeoIP2 City web service (`https://geoip.maxmind.com/geoip/v2.1/city/<ip>`) itself, with the account id and licence key as HTTP basic auth and a 3-second timeout. Nothing more needs installing. A lookup that fails (an unknown address, a rejected key, a timeout) records no location and keeps the event.

No screen offers these settings.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Locations are empty | The module is not active on the server that ingests, the database is missing, or no key is set. The **GeoIP** screen and `cmd=instance-info` say which |
| **MaxMind rejected the licence key. Check that it is current and permits GeoLite2 downloads. The database has not been changed.** | The key is wrong or deactivated. Generate a new one |
| *path* **is not writable by** *user* | The account running the command cannot write the database directory |
| **No command named "geoip-update-db".** | The module is not active. The command exists only while it is |

`cmd=instance-info` reports the age of the configured edition's file, and warns when it is over 60 days old or missing.

## From 1.x

| 1.x | 2.0 |
|---|---|
| **Options → GeoIP** | **Settings → Server configuration → GeoIP** |
| `refresh-geoip-db` added by hand to `OWA_SCHEDULED_JOBS` | Registered by the module. Remove the 1.x entry; an entry with the same name retunes the module's job |
| `cmd=repair-geo-encoding` for double-encoded place names | Removed. The 1.x migration repairs them as it copies each row |
| `$this->set( 'maxmind_geoip', … )` in `owa-config.php` | The `OWA_MAXMIND_` constants above. A file still using `$this` stops OWA; see [[Configuration\|v2-Configuration#a-file-that-uses-this]] |

## Related

- [[Data Retention|v2-Data-Retention]]: the reference data that goes stale
- [[Scheduled Jobs|v2-Scheduled-Jobs]]: `refresh-geoip-db` and the scheduler
