Select **Settings**, the gear at the foot of the navigation rail. The column beside the rail lists the settings screens in groups, from the whole installation down to one Profile. You see only the screens your role can open.

## Where Settings Are Set

![The General screen, with the settings column beside the rail](images/v2/settings/general.png)

| Group | Screen | What is on it |
|---|---|---|
| **My preferences** | **User profile** | Your own account: [[User Accounts\|User-Accounts]] |
| | **Application passwords** | See [[Application Passwords\|Application-Passwords]] |
| **Server configuration** | **General** | [Install-wide settings](#general) |
| | **Modules** | See [Modules](#modules) |
| | **Reporting cubes** | See [[Reporting Cubes\|Reporting-Cubes#the-reporting-cubes-screen]] |
| | **System health** | See [[Scheduled Jobs\|Scheduled-Jobs#the-system-health-screen]] |
| | **Data retention** | See [[Data Retention\|Data-Retention]] |
| | **Updates** | See [[Automatic Updates\|Automatic-Updates]] |
| | **GeoIP** | While the [[MaxMind GeoIP\|MaxMind-GeoIP]] module is active |
| | **AWS SQS** | While the [[AWS SQS\|Server-Roles#collectors-on-aws-sqs]] module is active |
| **Organization** | **Details** | The Organization's name |
| | **Users** | See [[User Accounts\|User-Accounts]] |
| **Property** | **Details** | Name, domain, attribution settings, **e-commerce Reporting** and **Currency**, and tracking tag settings |
| | **Goal event definitions** | See [[Goals\|Goals]] |
| | **Custom dimensions** | See [[Custom Dimensions\|Custom-Dimensions]] |
| | **Data retention** | See [[Data Retention\|Data-Retention#a-propertys-reporting-data]] |
| | **Access** | Who can see the Property: [[Organizations, Properties and Profiles\|Organizations-Properties-and-Profiles#access]] |
| **Profiles** | One entry per Profile | [A Profile's page](#a-profiles-page) |
| | **Add profile** | A new Profile of the Property |

The **Property** and **Profiles** groups are of the Property chosen in the Property chooser. Settings keeps the Property and date range you were reporting on, and the reports in the rail open on them again.

## General

The install-wide settings, in groups: **Tracking Request Processing**, **Reporting**, **REST API**, then the tracking tag groups **Page views**, **Clicks and downloads**, **Forms**, **Scroll depth**, **Site search**, **JavaScript errors**, **Visits and cookies** and **Privacy signals** (and **Page interaction recording** while the Domstream module is active). Each setting is described in the [Settings reference](#settings-reference).

| Control | What it does |
|---|---|
| **Update Configuration** | Saves the screen |
| **Reset Configuration to Default Values** | Puts every install-wide setting stored in the database back to its default, including those on **Data retention** and **Updates**, without asking first. The **GeoIP** and **AWS SQS** settings, and Property and Profile values, are kept |
| A field that is read-only | Its value comes from a constant in `owa-config.php`, named under the field. Change it there, or remove the constant to edit the field here |

The tracking tag settings are explained on [[Tracking Tag|Tracking-Tag#tag-settings]], spam detection on [[Spam Detection|Spam-Detection]], and the IP address and URL settings on [[Privacy|Privacy]].

## Modules

![The Modules screen](images/v2/settings/modules.png)

| Column or control | What it shows or does |
|---|---|
| **Module** | Its name and what it does |
| **Current Schema**, **Required Schema**, **Schema Up to Date?** | The module's database schema version, the version its code needs, and whether they match. A module behind blocks the installation until its [[update\|Updating]] runs |
| **Activate**, **Deactivate** | Turns the module on or off |
| **Active while** *constant* **is set** | The module is turned on by a constant in `owa-config.php`, such as `OWA_SQS_QUEUE_URL` for AWS SQS. Remove the constant to turn it off |

From the [[command line|Command-Line-Interface]]: `php cli.php cmd=activate module=<name>` and `cmd=deactivate`.

## A Profile's Page

A Profile's entry in the column opens its page, which has three tabs:

| Tab | What is on it |
|---|---|
| **Tracking tag** | The tag to paste into your pages, and the Profile's [[tracking tag settings\|Tracking-Tag]]. **Save and republish** saves them and publishes the Profile's tracker |
| **Observation settings** | **Page URLs** (**URL Parameters**), **Campaign parameters** and **Privacy and exclusions** (**Anonymize IP Addresses**, **Excluded IP Addresses**). **Save Settings** saves them |
| **Details** | The Profile's name, domain or app ID, and description. **Delete Profile** is here |

![A Profile's Observation settings tab](images/v2/settings/observation-settings.png)

## How a Value Is Inherited

A value applies at the level it is saved at and every level below it: the installation, then the Property, then each Profile of the Property. The **Scopes** column of the [Settings reference](#settings-reference) lists the levels each setting can be saved at. A Property or Profile screen shows only the settings that can be saved there.

**URL Parameters** adds instead: the parameters on a Profile's list and on the installation's are all removed. A Profile cannot take a parameter off the installation's list.

On a Property or Profile screen, each setting has an **Override** switch:

![A Property's attribution settings: Attribution lookback overridden, Read utm_ Campaign Parameters inherited, Campaign Parameter Names with nothing to inherit](images/v2/settings/property-override.png)

| Switch | The setting | The note under it |
|---|---|---|
| Off | Shows the value in force, which you cannot edit | **Set at the** *level* **level.** |
| On | Editable. Saving stores the value at this level, even when it equals the inherited one | **Overrides the** *level* **level value of** *value*. |

Saving with the switch off removes the value stored at this level. A setting has no switch when there is nothing to inherit (no value above it and no default), or when a constant in `owa-config.php` sets it.

## Roles and Permissions

Every signed-in user has **My preferences**. The other groups are for [[administrators|User-Permissions]].

## Settings Reference

<!-- The tables below are generated from the code. To change one, change the code; an edit to a generated section is overwritten. -->

<!-- BEGIN GENERATED: settings -->

### `base`

| Setting | Constant | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|---|
| `additionalCss` | `OWA_ADDITIONAL_CSS` | — | — | — | config only | Stylesheets added to every report page after OWA's own, as paths under public/ such as base/css/my-theme.css. None by default. |
| `admin_notice_email` | `OWA_ADMIN_NOTICE_EMAIL` | (empty) | text; an e-mail address, or several separated by commas. | install | database | **Admin Notice E-mail Address** — Where notices for OWA's administrators are e-mailed, such as an update that installed or failed. Separate several with commas. Empty sends them to every admin user's address. |
| `anonymize_ips` | — | `false` | boolean | install, profile | database | **Anonymize IP Addresses** — Stores visitors’ IP addresses with the last octet of an IPv4 address, or the last 64 bits of an IPv6 address, set to zero. |
| `app_passwords_enabled` | — | `true` | boolean | install | database | **Allow Application Passwords** — Whether REST API requests can authenticate with an application password, which each user makes under My Preferences. Off refuses every one; the passwords are kept and work again when it is turned back on. |
| `app_passwords_require_https` | — | `true` | boolean | install | database | **Application Passwords Need HTTPS** — Whether an application password is refused on a request that did not arrive over HTTPS. Turn off only on a development install without TLS. |
| `archive_old_events` | `OWA_ARCHIVE_OLD_EVENTS` | `true` | — | — | config only | Whether the file event queue moves a processed batch file to its archive directory instead of deleting it. On by default. |
| `assets_url` | `OWA_ASSETS_URL` | (empty) | — | — | config only | Where the built static files under public/ are served from, set by OWA_ASSETS_URL: the report screens' scripts, styles, fonts and images, the tracker and its chunks, and the Profiles' tracking bundles. Empty is the public URL followed by public/. |
| `async_log_dir` | `OWA_ASYNC_LOG_DIR` | (empty) | — | — | config only | The file event queue's directory: its batches, archive and dead letters, which only the cron user writes. Empty uses owa-data/queue/. The web server writes beacons to an inbox beside it, owa-data/logs/incoming-tracking-events/ (or incoming-tracking-events/ in this directory when it is set), which the drain copies them out of. |
| `attribution_lookback_days` | — | `90` | integer; 0–365 | install, property | database | **Attribution lookback (days)** — How far back a session that arrives directly takes the visitor’s last campaign, search or referral visit as its attributed source. A change reaches past reports when their days are rebuilt (cube-rebuild). |
| `auto_update` | `OWA_AUTO_UPDATE` | `true` | boolean | install | database | **Install Updates Automatically** — Whether OWA downloads and installs its own releases, those Releases To Install names. Never on a version control checkout. |
| `auto_update_days` | `OWA_AUTO_UPDATE_DAYS` | (empty) | text; a list of days such as sat,sun: mon, tue, wed, thu, fri, sat or sun, separated by commas. | install | database | **Update Days** — The days an update may start on, such as sat,sun: within the Update Window on those days, or at any hour of them when there is no window. Empty: any day. |
| `auto_update_download_url` | `OWA_AUTO_UPDATE_DOWNLOAD_URL` | `https://updates.openwebanalytics.com/download/` | — | — | config only | Where every release download comes from: &lt;this>/&lt;version>/owa_&lt;version>_packaged.tar, its .sig and SHA256SUMS. The default is OWA's update host, which redirects to GitHub. A release chosen from the listing is checked against the listing's SHA-256; one installed by its version with cmd=core-install is checked against its signature. |
| `auto_update_email_success` | `OWA_AUTO_UPDATE_EMAIL_SUCCESS` | `true` | boolean | install | database | **E-mail When An Update Installs** — Whether the admins are e-mailed when an update installs. A failed update is always e-mailed. |
| `auto_update_ignore_parent_vcs` | `OWA_AUTO_UPDATE_IGNORE_PARENT_VCS` | `false` | — | — | config only | Whether automatic updates and cmd=core-install pass over a version control checkout (git, svn, hg or bzr) in a directory above OWA, for an OWA directory the parent repository ignores. One in the OWA directory itself always stops them. Off by default. |
| `auto_update_level` | `OWA_AUTO_UPDATE_LEVEL` | `minor` | select; one of `minor` (Patch and minor releases), `major` (Patch, minor and major releases) | install | database | **Releases To Install** — Patch releases fix bugs and security problems; minor releases also add features; major releases can change what OWA needs and how it works. A release that does not install over the installed one is skipped for the highest that does, and installs on a later update. |
| `auto_update_releases_url` | `OWA_AUTO_UPDATE_RELEASES_URL` | `https://updates.openwebanalytics.com/releases` | — | — | config only | The releases listing automatic updates choose from, in GitHub's format. The default is OWA's update host, which redirects to GitHub; each request adds from=&lt;installed version>. Downloads come from auto_update_download_url. |
| `auto_update_window` | `OWA_AUTO_UPDATE_WINDOW` | `02:00-06:00` | text; two times, HH:MM-HH:MM, such as 02:00-06:00. | install | database | **Update Window** — The time an update may start in, such as 02:00-06:00, in this installation's timezone; patches wait for it too. Empty: any time, as soon as a release is downloaded. |
| `backup_dir` | `OWA_BACKUP_DIR` | (empty) | — | — | config only | The directory cmd=backup writes to when it is given no dir=. It must be outside OWA's directory. Empty: cmd=backup needs dir=. |
| `campaignKeys` | — | `[]` | map | install, property, profile | database | **Campaign Parameter Names** — Renames the URL parameters campaign tags are read from, as role=parameter pairs separated by commas, such as source=src, medium=channel. The roles are source, medium, campaign, search_terms and ad; a role not named keeps its ns-prefixed name, such as owa_source. |
| `campaignUtmParams` | — | `true` | boolean | install, property | database | **Read utm_ Campaign Parameters** — Reads utm_source, utm_medium, utm_campaign, utm_term and utm_content from a landing URL as well as OWA’s own owa_ parameters. When a URL carries both, the owa_ value is used. Applies to visits recorded after the change. |
| `capabilities` | `OWA_ROLE_CAPABILITIES` | `{"admin":["install_schema","view_site_list","view_reports","edit_settings","edit_sites","create_properties","edit_users","edit_modules","edit_reports","edit_own_email"],"analyst":["install_schema","view_site_list","view_reports"],"viewer":["install_schema","view_site_list","view_reports"],"everyone":["install_schema"]}` | — | — | config only | Which capabilities each user role has, as role => list of capabilities. OWA_ROLE_CAPABILITIES adds capabilities to these roles. |
| `config_file` | — | — | — | — | config only | The path of the configuration file OWA reads at boot: always owa-config.php in the OWA directory. |
| `cookie_persistence` | `OWA_COOKIE_PERSISTENCE` | `true` | — | — | config only | Whether the cookies OWA's server sets, such as the login cookie, outlast the browser session. Off makes them session cookies. |
| `cube_rebuild_window_days` | `OWA_CUBE_REBUILD_WINDOW_DAYS` | `7` | — | — | config only | How many recent days of the reporting cube partition-rotate keeps in daily partitions. Default 7. |
| `cube_retention_months` | — | — | integer; 1–1200; blank: Same as event data | install, property | database | **Keep reporting data (months)** — How many months reports can show. Shortening it removes older months from reports only: they are rebuilt from the event data if it is lengthened again, as far back as event data is kept. Leave blank to keep as much as event data. |
| `currencyISO3` | — | `USD` | text; a three-letter ISO 4217 code, such as USD. | install, property | database | **Currency** — The ISO 4217 code revenue is recorded and reported in, such as USD or EUR. A purchase that names no currency is recorded in this one. |
| `currencyLocal` | `OWA_CURRENCY_LOCAL` | `en_US` | — | — | config only | The locale revenue is formatted with in reports, such as en_US. |
| `data_dir` | `OWA_DATA_DIR` | — | — | — | config only | The directory OWA keeps its own files in: logs and the file event queue (logs/, the one folder the web server writes), downloads for automatic updates, GeoIP data, and overrides of conf/ files with the user-agent patterns (conf/). Set by OWA_DATA_DIR; defaults to owa-data/ in the OWA directory. |
| `db_host` | `OWA_DB_HOST` | (empty) | — | — | config only | The host name of the database server. |
| `db_make_persistant_connections` | `OWA_DB_PERSISTENT_CONNECTIONS` | `false` | — | — | config only | Whether OWA opens persistent database connections that PHP reuses across requests. Off by default. |
| `db_name` | `OWA_DB_NAME` | (empty) | — | — | config only | The name of the database OWA uses. |
| `db_password` | `OWA_DB_PASSWORD` | — | — | — | config only | The database user's password. |
| `db_port` | `OWA_DB_PORT` | `3306` | — | — | config only | The port the database server listens on. Default 3306. |
| `db_type` | `OWA_DB_TYPE` | `mysql` | — | — | config only | The database driver: mysql (PDO where available, otherwise mysqli), mysqli or pdo_mysql. Default mysql. |
| `db_user` | `OWA_DB_USER` | (empty) | — | — | config only | The user name OWA connects to the database as. |
| `default_reporting_period` | `OWA_DEFAULT_REPORTING_PERIOD` | `last_seven_days` | — | — | config only | The date range a report shows when none is chosen. Default last_seven_days. |
| `directory_index_pages` | — | `["index.html","index.htm","index.php","default.htm","default.html","default.aspx","default.asp"]` | — | install | database | The file names a web server serves for a directory, as a list or separated by commas. A page path whose last segment is one of them, in any case, is recorded without it: /store/index.html and /store are counted as one page. Applies to events recorded after the change; paths already stored keep theirs. |
| `disableAllEndpoints` | `OWA_DISABLE_ALL_ENDPOINTS` | `false` | — | — | config only | When true, turns off every entry point: index.php, log.php, api/index.php, cli.php and install.php. |
| `disabledEndpoints` | `OWA_DISABLED_ENDPOINTS` | `[]` | — | — | config only | Entry points to turn off, by their paths from the install's directory: index.php (the admin and reports), api/index.php (the REST API), log.php, install.php, cli.php. A list, or a string of one or several separated by commas. Empty by default. |
| `enableEcommerceReporting` | — | `false` | boolean | install, property | database | **e-commerce Reporting** — Adds e-commerce metrics to reports. |
| `error_log_file` | `OWA_ERROR_LOG_FILE` | (empty) | — | — | config only | The path of OWA's error log. Empty uses a file in owa-data/logs/ named errors_ followed by a hash of the instance. |
| `excluded_ips` | — | (empty) | text | install, profile | database | **Excluded IP Addresses** — A comma-separated list of IP addresses whose requests are not recorded. |
| `geolocation_lookup` | — | `false` | — | — | config only | Whether OWA resolves a location from each visitor's IP address. Turned on by the Maxmind GeoIP module when it is active. |
| `link_template` | `OWA_LINK_TEMPLATE` | `%s?%s` | — | — | config only | The sprintf format OWA builds its own links with: the URL, then the query string. Default %s?%s. |
| `log_level` | `OWA_LOG_LEVEL` | `notice` | — | — | config only | The lowest level written to OWA's error log: info, notice, warning or error. Default notice. info adds routine progress, such as each scheduled job run. Debug lines are written only when OWA_DEBUG is true. |
| `login_throttle_max_failures` | `OWA_LOGIN_THROTTLE_MAX_FAILURES` | `5` | — | — | config only | How many failed sign-ins by one user name, or from one client address, within login_throttle_window refuse its further sign-ins. 0 counts and refuses nothing. Default 5. |
| `login_throttle_window` | `OWA_LOGIN_THROTTLE_WINDOW` | `900` | — | — | config only | The time, in seconds, after a first failed sign-in within which the next ones are counted with it, and after the last one that sign-ins are refused. Default 900 (15 minutes). |
| `logo_image_path` | `OWA_LOGO_IMAGE_PATH` | `base/i/owa-logo.svg` | — | — | config only | The logo shown in the header of OWA's screens, as a path under public/. |
| `mailer-from` | `OWA_MAILER_FROM` | (empty) | — | — | config only | The address OWA's e-mail is sent from. Empty uses owa@ and the host of public_url, or the web server's host name when public_url is not set. |
| `mailer-fromName` | `OWA_MAILER_FROM_NAME` | `OWA Server` | — | — | config only | The sender name on OWA's e-mail. Default OWA Server. |
| `mailer-host` | `OWA_MAILER_HOST` | (empty) | — | — | config only | The SMTP server host, used when mailer-use-smtp is on. |
| `mailer-options` | `OWA_MAILER_OPTIONS` | `[]` | — | — | config only | Options for the SMTP connection's stream context, as an array (PHPMailer's SMTPOptions), such as [ 'ssl' => [ 'cafile' => '/path/to/ca.pem' ] ]. Used when mailer-use-smtp is on. None by default. |
| `mailer-password` | `OWA_MAILER_PASSWORD` | (empty) | — | — | config only | The password for the SMTP server, used with mailer-username. |
| `mailer-port` | `OWA_MAILER_PORT` | (empty) | — | — | config only | The SMTP server port. Empty uses the mail library's default. |
| `mailer-smtpAuth` | `OWA_MAILER_SMTP_AUTH` | `false` | — | — | config only | Whether OWA authenticates to the SMTP server. Off by default. |
| `mailer-use-smtp` | `OWA_MAILER_USE_SMTP` | `false` | — | — | config only | Whether OWA sends e-mail through an SMTP server instead of PHP's mail(). Off by default. |
| `mailer-username` | `OWA_MAILER_USERNAME` | (empty) | — | — | config only | The user name for the SMTP server, used with mailer-password. |
| `maxCustomVars` | `OWA_MAX_CUSTOM_VARS` | `5` | — | — | config only | How many numbered custom variables (cv1, cv2 and so on) a 1.x-format beacon may carry. The 2.0 tracker sends none, and rows migrated from 1.x keep all five. Default 5. |
| `nonce_expiration_period` | `OWA_NONCE_EXPIRATION_PERIOD` | `7200` | integer; 1– | — | config only | The length, in seconds, of the time window a form nonce is issued for. Default 7200 (2 hours); 0 or less is read as 7200. |
| `partition_detail_months` | `OWA_PARTITION_DETAIL_MONTHS` | `36` | — | — | config only | How many recent months of a partitioned table keep their fine-grained partitions before partition-rotate may merge older ones. Default 36. |
| `partition_max_partitions` | `OWA_PARTITION_MAX_PARTITIONS` | `0` | — | — | config only | The most partitions partition-rotate lets one table hold. 0 uses the built-in ceiling of 400. |
| `public_path` | `OWA_PUBLIC_PATH` | (empty) | — | — | config only | The filesystem path of OWA's public/ directory. Empty uses public/ inside the OWA directory. |
| `public_url` | `OWA_PUBLIC_URL` | (empty) | — | — | config only | The URL of the OWA directory, ending in a slash. Links, assets and tracker URLs are built from it. |
| `query_string_filters` | — | (empty) | text | install, profile | database | **URL Parameters** — A comma-separated list of URL parameters, such as session, state or personal ones, that OWA removes before storing a page's URL, its referring URL and a clicked link's URL, and leaves out of the page query string reports group by. Campaign tags are still read from a URL before its parameters are removed. Applies to events recorded after a change. |
| `queue_tracking_events` | `OWA_QUEUE_TRACKING_EVENTS` | `false` | — | install | database | Whether log.php queues each beacon for the drain-tracker-ingest job instead of writing it as it arrives. A collector always queues. The queue is the file queue unless a queue module is configured, such as AWS SQS by OWA_SQS_QUEUE_URL. |
| `raw_retention_months` | — | — | integer; 1–1200; blank: Keep everything | install | database | **Keep event data (months)** — How many months of tracked events to keep. Older months are deleted at the next daily maintenance run and **cannot be recovered**. Reporting data can never reach further back than this. Leave blank to keep everything. |
| `report_wrapper` | `OWA_REPORT_WRAPPER` | `wrapper_default.php` | — | — | config only | The template that wraps OWA's admin and report pages. Default wrapper_default.php. |
| `reserved_words` | `OWA_RESERVED_WORDS` | `{"do":"action"}` | — | — | config only | Request parameters read under another name, as name => alias. By default a parameter named action is read as do. |
| `scheduled_jobs` | `OWA_SCHEDULED_JOBS` | `[]` | — | — | config only | Changes to the scheduled jobs, keyed by job name: a different schedule or params, a job turned off, or a job of your own. |
| `server_role` | `OWA_SERVER_ROLE` | `full` | — | — | config only | What this server does, set by OWA_SERVER_ROLE: full (everything, and the only role that runs the scheduler; the default), collector (receives beacons and queues them, with no database) or api (the REST API). A comma list combines roles, such as collector,api. |
| `session_length` | `OWA_SESSION_LENGTH` | `1800` | — | — | config only | How long a visitor can be inactive before their next event starts a new session, in seconds. Default 1800 (30 minutes). |
| `spam_detection` | — | `normal` | select; one of `normal` (Normal), `strict` (Strict) | install | database | **Spam Detection** — **Normal** blocks requests whose user agent names a robot or crawler. **Strict** also checks that a request looks like it came from the browser it claims to be, from a page of your site, with an ordinary URL. |
| `spam_threshold` | — | `5` | text; a number of at least 0.1 with at most one decimal place, or blank. | install | database | **Spam Threshold** — A request whose spam score reaches this number is not recorded. Leave blank to record every request; each one still gets a score. |
| `start_page` | `OWA_START_PAGE` | `base.reportingHome` | — | — | config only | The screen OWA opens after login, and when index.php is requested with no action. Default base.reportingHome. |
| `timezone` | `OWA_TIMEZONE` | `America/Los_Angeles` | timezone | install | database | **Reporting Timezone** — The timezone reports count days in. **Changing this is not retroactive.** Each request is filed under a calendar day in the timezone in effect when it is recorded, so a change applies only to traffic recorded after it, and reports spanning the change mix the two. A day boundary can move by up to 21 hours. |
| `tracker_clicks` | — | `true` | boolean | install, property, profile | database | **Track Clicks** — Sends a click event for each click, with the element clicked and where the link led. |
| `tracker_cookie_domain` | — | (empty) | text; a domain name, such as example.com. | install, property | database | **Tracker Cookie Domain** — The domain the tracker’s cookies are set on, such as example.com to share them across its subdomains. Empty uses the page’s own domain. |
| `tracker_download_extensions` | — | `pdf, doc, docx, xls, xlsx, ppt, pptx, csv, txt, rtf, zip, gz, tar, rar, 7z, dmg, pkg, exe, mp3, wav, mp4, mov, avi, wmv, epub, mobi, key, pps, mpeg, mpg, mid, midi, wma` | text; a comma-separated list of file extensions, without the dot. | install, property, profile | database | **Download File Extensions** — A click on a link to a file with one of these extensions is a download. Separate them with commas. |
| `tracker_exceptions` | — | `true` | boolean | install, property, profile | database | **Track JavaScript Errors** — Sends an exception event for each uncaught JavaScript error on the page, once per page view for each message, source file and line. The browser's ResizeObserver loop notice is not sent. |
| `tracker_forms` | — | `true` | boolean | install, property, profile | database | **Track Forms** — Sends an event when a visitor starts and when they submit a form. |
| `tracker_honor_privacy_signals` | — | `true` | boolean | install, property, profile | database | **Honor Privacy Signals** — Leaves a browser that sends Do Not Track or Global Privacy Control untracked, and erases OWA’s cookies in it. Off, those browsers are tracked like any other. |
| `tracker_page_views` | — | `true` | boolean | install, property, profile | database | **Track Page Views** — Sends a page view when the page loads. |
| `tracker_route_changes` | — | `false` | boolean | install, property, profile | database | **Track Route Changes** — For single-page applications: sends a page view when the URL changes without a page load. |
| `tracker_scroll` | — | `true` | boolean | install, property, profile | database | **Track Scroll Depth** — Sends an event when the visitor scrolls a page, at the deepest scroll threshold reached, and another if they return to the page and scroll further. |
| `tracker_scroll_thresholds` | — | `25, 50, 75, 90` | text; a comma-separated list of percentages from 1 to 100. | install, property, profile | database | **Scroll Thresholds** — The scroll depths, in percent of the page, that a page view's deepest point is reported at. Separate them with commas. |
| `tracker_session_cookie_days` | — | `364` | integer; 0–400 | install, property, profile | database | **Session Cookie Lifetime (days)** — How long the session cookie, which carries a visitor’s session history, lasts after their last visit. 0 ends it when the browser closes. At most 400. |
| `tracker_site_search` | — | `true` | boolean | install, property, profile | database | **Track Site Search** — Sends a search event when a page’s URL carries one of the site search parameters. |
| `tracker_site_search_params` | — | `q, s, search, query, keyword` | text; a comma-separated list of URL parameter names. | install, property, profile | database | **Site Search Parameters** — The URL parameters that carry a search term on your site. Separate them with commas. |
| `tracker_visitor_cookie_days` | — | `364` | integer; 0–400 | install, property | database | **Visitor Cookie Lifetime (days)** — How long the visitor cookie lasts after a visitor’s last visit. **0 ends it when the browser closes**, and each browser session then counts as a new visitor. At most 400. |
| `tracking_url` | `OWA_TRACKING_URL` | (empty) | — | — | config only | Where log.php is reached, ending in a slash, set by OWA_TRACKING_URL: the tracking tags and bundles send beacons there. Empty is the public URL. |
| `trusted_proxies` | `OWA_TRUSTED_PROXIES` | `[]` | — | — | config only | Proxies in front of OWA with public addresses, as a list of IP addresses and CIDR ranges. The client address is the first one, from the right of X-Forwarded-For and the connecting address, that is neither private nor listed here. A server that sends events with the PHP SDK forwards the visitor's address, so it must be listed. Empty by default. |
| `ua-regexes` | `OWA_UA_REGEXES` | (empty) | — | — | config only | The path of a user-agent regexes.php file to parse user agents with. Empty uses owa-data/conf/ua-parser/regexes.php if present, otherwise the patterns that ship with this release. |
| `user_id_illegal_chars` | `OWA_USER_ID_ILLEGAL_CHARS` | `[" ",";","'","\"","\|",")","("]` | — | — | config only | Characters a user name may not contain. |

### `domstream`

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `record` | `false` | boolean | install, property, profile | database | **Record Page Interactions** — Records pointer movement, clicks and key presses (never the keys) so a visit can be played back. |
| `sample_rate` | `100` | integer; 0–100 | install, property, profile | database | **Recording Sample Rate (%)** — The share of page loads recorded, from 0 to 100. |

### `maxmind_geoip`

| Setting | Constant | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|---|
| `db_edition` | `OWA_MAXMIND_EDITION` | `GeoLite2-City` | select; one of `GeoLite2-City`, `GeoLite2-Country` | install | database | **Database Edition** — City resolves city, region and country. Country resolves only the country and is a fraction of the size. Changing this changes both the file downloaded and the file read. |
| `db_license_key` | `OWA_MAXMIND_LICENSE_KEY` | (empty) | text | install | database | **Licence Key** — The MaxMind licence key a GeoLite2 database is downloaded with. |
| `lookup_method` | `OWA_MAXMIND_LOOKUP_METHOD` | `city_lite_db` | — | install | database | How locations are resolved: city_lite_db reads the local GeoLite2 database, geoip_city_isp_org_web_service queries the MaxMind web service. |
| `ws_license_key` | `OWA_MAXMIND_WS_LICENSE_KEY` | — | — | install | database | The licence key for the MaxMind web service lookup. Also used to download the database when db_license_key is empty. |
| `ws_user_name` | `OWA_MAXMIND_WS_USER_NAME` | — | — | install | database | The MaxMind account id for the web service lookup. |

### `sqs`

| Setting | Constant | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `region` | `OWA_SQS_REGION` | text; An AWS region looks like us-east-1. | install | database | **AWS Region** — The region the tracker-ingest queues live in, such as us-east-1. |

Every module also stores `is_active` and `schema_version`, which the framework manages. Settings that hold OWA's own state, or values derived at boot, are not listed.

<!-- END GENERATED: settings -->

Constants that are not settings, such as the database connection, the keys and salts and `OWA_SECRET`, are on [[Configuration|Configuration#owa-configphp]]; the AWS SQS credentials on [[Server Roles|Server-Roles#collectors-on-aws-sqs]]; `OWA_MAXMIND_DATA_DIR` on [[MaxMind GeoIP|MaxMind-GeoIP]]. `OWA_MYSQL_CLIENT_FLAGS` sets the client flags the mysqli driver connects with, such as `MYSQLI_CLIENT_SSL`; the pdo_mysql driver ignores it.

## Changes from 1.x

The 1.x constants `OWA_QUEUE_EVENTS` and `OWA_USE_STATIC_CONFIG_ONLY` are described on [[Server Roles|Server-Roles#changes-from-1x]].
