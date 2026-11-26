> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Configuration|Configuration]].

Every setting has a default in code. A setting stored in the database can be changed on a settings screen. A setting marked **config only** in the tables below is read from `owa-config.php` or from code, and no screen changes it.

When a setting's **Constant** is defined in `owa-config.php`, the setting takes the constant's value whatever is stored. Its field on a settings screen is read-only and names the constant.

## Where settings are set

Select **Settings**, the gear at the foot of the navigation rail. The column beside the rail lists the settings screens in groups, widest scope first. You see only the screens your role's capabilities allow.

| Group | Screen | Action (`do=`) | Capability | Settings on it |
|---|---|---|---|---|
| **My preferences** | **User profile** | `base.myProfile` | `view_site_list` | Your own account |
| | **Application passwords** | `base.myAppPasswords` | `view_site_list` | See [[Application Passwords\|v2-Application-Passwords]] |
| **Server configuration** | **General** | `base.optionsGeneral` | `edit_settings` | **Tracking Request Processing** (including spam detection: see [[Spam Detection\|v2-Spam-Detection]]), **Visitor Announcements**, **Reporting**, **REST API**, and the tracking tag groups |
| | **Modules** | `base.optionsModules` | `edit_modules` | None: activates and deactivates modules |
| | **Reporting cubes** | `base.cubeStatus` | `edit_modules` | None: see [[Reporting Cubes\|v2-Reporting-Cubes]] |
| | **System health** | `base.systemHealth` | `edit_modules` | None: the scheduler, its jobs, the job queue, tracker ingest and spam blocks |
| | **Data retention** | `base.optionsRetention` | `edit_settings` | `raw_retention_months`, `cube_retention_months` |
| | **GeoIP** | `maxmind_geoip.optionsGeoip` | the admin role | `db_license_key`, `db_edition`. While the MaxMind GeoIP module is active |
| | **AWS SQS** | `sqs.optionsSqs` | the admin role | `region`. While the AWS SQS module is active |
| **Organization** | **Details** | `base.organizationProfile` | `edit_settings` | The Organization's name |
| | **Users** | `base.users` | `edit_users` | User accounts |
| **Property** | **Details** | `base.propertyProfile` | `edit_sites` | `attribution_lookback_days`, `campaignUtmParams`, `campaignKeys`, `enableEcommerceReporting`, `currencyISO3`, and the tracking tag groups |
| | **Goal event definitions** | `base.goalEventDefinitions` | `edit_settings` | The Property's goal event definitions. See [[Event Properties\|v2-Event-Properties#goal-events]]. |
| | **Custom dimensions** | `base.customDimensions` | `edit_settings` | See [[Custom Dimensions\|v2-Custom-Dimensions]] |
| | **Data retention** | `base.propertyRetention` | `edit_settings` | `cube_retention_months` |
| | **Access** | `base.propertyAccess` | `edit_sites` | Which users can see the Property, and with which capabilities |
| **Profiles** | one entry per Profile | `base.sitesInvocation` | `edit_sites` | Opens the Profile's page (below) |
| | **Add profile** | `base.sitesProfile` | `edit_sites` | A new Profile of the Property |

The **Property** and **Profiles** groups are of the Property chosen in the Property chooser. The gear keeps the Property and the date range you were reporting on: saving a setting returns you to its screen with both, and the reports in the rail open on the same Property and date range.

![The settings column beside the rail](images/v2/settings-column.png)

A Profile's page has three tabs:

| Tab | Action (`do=`) | Settings on it |
|---|---|---|
| **Tracking tag** | `base.sitesInvocation` | The tracking tag groups, under **Tracker Settings**. **Save and republish** republishes the Profile's tracking bundle. |
| **Observation settings** | `base.profileSettings` | `query_string_filters` under **Page URLs**; `campaignKeys` under **Campaign parameters**; `anonymize_ips`, `excluded_ips`, `log_named_users` under **Privacy and exclusions**; `announce_visitors`, `notice_email` under **Visitor announcements** |
| **Details** | `base.sitesProfile` | The Profile's name, domain and other details |

The tracking tag groups are **Page views**, **Clicks and downloads**, **Forms**, **Scroll depth**, **Site search**, **JavaScript errors** and **Visits and cookies**, plus **Page interaction recording** while the Domstream module is active. See [[Tracking Tag|v2-Tracking-Tag#tag-settings]].

### Module settings screens

The MaxMind GeoIP module's **GeoIP** screen and the AWS SQS module's **AWS SQS** screen are listed under **Server configuration** while their module is active, for users with the admin role. A module's settings screen is built from the settings it registers, like Base's.

## How a value is inherited

A value applies at the level it is saved at and every level below it: the install, then the Property, then each Profile of the Property. The **Scopes** column in the tables below lists the levels a setting may be stored at. You can set a value below the install only for the settings that a Property or Profile screen shows.

On a Property or Profile screen, each such field has an **Override** switch:

| Switch | The field | The note beneath it |
|---|---|---|
| Off | Disabled, showing the value in force | **Currently set at the** *level* **level.** |
| On | Editable. Saving stores the value at this level, even when it equals the inherited one. | **Overrides the** *level* **level value of** *value*. |

Saving with the switch off removes any value stored at this level. A field with nothing above it to inherit, neither a stored value nor a default, has no switch. A field governed by a constant has no switch either.

![A Property's Details screen with two settings overridden and one inherited](images/v2/settings-override-switch.png)

## Settings reference

> The tables below are generated from the code. To change one, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: settings -->

### `base`

| Setting | Constant | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|---|
| `additionalCss` | `OWA_ADDITIONAL_CSS` | — | — | — | config only | Stylesheets added to every report page after OWA's own, as paths under public/ such as base/css/my-theme.css. None by default. |
| `admin_notice_email` | `OWA_ADMIN_NOTICE_EMAIL` | (empty) | text; Admin Notice E-mail Address is an e-mail address, or several separated by commas. | install | database | **Admin Notice E-mail Address** — Where notices for OWA's administrators are e-mailed, such as an update that installed or failed. Separate several with commas. Empty sends them to every admin user's address. |
| `announce_visitors` | — | `false` | boolean | install, profile | database | **Announce New Visitors Via E-mail** — Announces each new visitor to your web site via e-mail. If you have a lot of visitors then you probably want to keep this feature turned off. |
| `anonymize_ips` | — | `false` | boolean | install, profile | database | **Anonymize IP Addresses** — Anonymizes the IP addresses of visitors by removing the last octet from their IP address. |
| `app_passwords_enabled` | — | `true` | boolean | install | database | **Allow Application Passwords** — Whether REST API requests can authenticate with an application password, which each user makes under My Preferences. Off refuses every one; the passwords are kept and work again when it is turned back on. |
| `app_passwords_require_https` | — | `true` | boolean | install | database | **Application Passwords Need HTTPS** — Whether an application password is refused on a request that did not arrive over HTTPS. Turn off only on a development install without TLS. |
| `archive_old_events` | `OWA_ARCHIVE_OLD_EVENTS` | `true` | — | — | config only | Whether the file event queue moves a processed batch file to its archive directory instead of deleting it. On by default. |
| `assets_url` | `OWA_ASSETS_URL` | (empty) | — | — | config only | Where the built static files under public/ are served from, set by OWA_ASSETS_URL: the report screens' scripts, styles, fonts and images, the tracker and its chunks, and the Profiles' tracking bundles. Empty is the public URL followed by public/. |
| `async_log_dir` | `OWA_ASYNC_LOG_DIR` | (empty) | — | — | config only | The file event queue's directory: its batches, archive and dead letters, which only the cron user writes. Empty uses owa-data/queue/. The web server writes beacons to an inbox beside it, owa-data/logs/incoming-tracking-events/ (or incoming-tracking-events/ in this directory when it is set), which the drain copies them out of. |
| `attribution_lookback_days` | — | `90` | integer; 0–365 | install, property | database | **Attribution lookback (days)** — How far back a session that arrives directly takes the visitor’s last campaign, search or referral visit as its attributed source. A change reaches past reports when their days are rebuilt (cube-rebuild). |
| `auto_update` | `OWA_AUTO_UPDATE` | `true` | boolean | install | database | **Install Updates Automatically** — Whether OWA downloads and installs its own patch and minor releases. Never on a version control checkout, and never a major release. |
| `auto_update_days` | `OWA_AUTO_UPDATE_DAYS` | (empty) | text; Update Days is a list of days such as sat,sun: mon, tue, wed, thu, fri, sat or sun, separated by commas. | install | database | **Update Days** — The days an update may start on, such as sat,sun. Empty: any day. |
| `auto_update_download_url` | `OWA_AUTO_UPDATE_DOWNLOAD_URL` | `https://updates.openwebanalytics.com/download/` | — | — | config only | Where every release download comes from: &lt;this>/&lt;version>/owa_&lt;version>_packaged.tar, its .sig and SHA256SUMS. The default is OWA's update host, which redirects to GitHub. A release the listing chose keeps the listing's SHA-256 to check; one fetched by its version (cmd=core-install) is proved by its signature. Config-only, as auto_update_releases_url is. |
| `auto_update_email_success` | `OWA_AUTO_UPDATE_EMAIL_SUCCESS` | `true` | boolean | install | database | **E-mail When An Update Installs** — Whether the admins are e-mailed when an update installs. A failed update is always e-mailed. |
| `auto_update_level` | `OWA_AUTO_UPDATE_LEVEL` | `minor` | select; one of `Patch and minor releases`, `Patch releases only` | install | database | **Releases To Install** — Patch releases fix bugs and security problems; minor releases also add features. |
| `auto_update_releases_url` | `OWA_AUTO_UPDATE_RELEASES_URL` | `https://updates.openwebanalytics.com/releases` | — | — | config only | The releases listing automatic updates choose from, in GitHub's format. The default is OWA's update host, which redirects to GitHub; each request adds from=&lt;installed version>. Config-only: a web admin cannot change where the releases are chosen from; downloads come from auto_update_download_url. |
| `auto_update_window` | `OWA_AUTO_UPDATE_WINDOW` | `02:00-06:00` | text; Update Window is two times, HH:MM-HH:MM, such as 02:00-06:00. | install | database | **Update Window** — The time an update may start in, such as 02:00-06:00, in this installation's timezone; patches wait for it too. Empty: any time, as soon as a release is downloaded. |
| `backup_dir` | `OWA_BACKUP_DIR` | (empty) | — | — | config only | The directory cmd=backup writes to when it is given no dir=. It must be outside the web root. Empty: cmd=backup needs dir=. |
| `campaignKeys` | — | `[]` | map | install, property, profile | database | **Campaign Parameter Names** — Renames the URL parameters campaign tags are read from, as role=parameter pairs separated by commas, such as source=src, medium=channel. The roles are source, medium, campaign, search_terms and ad; a role not named keeps its ns-prefixed name, such as owa_source. |
| `campaignUtmParams` | — | `true` | boolean | install, property | database | **Read utm_ Campaign Parameters** — Reads utm_source, utm_medium, utm_campaign, utm_term and utm_content from a landing URL as well as OWA’s own owa_ parameters. When a URL carries both, the owa_ value is used. Applies to visits recorded after the change. |
| `capabilities` | `OWA_ROLE_CAPABILITIES` | `{"admin":["install_schema","view_site_list","view_reports","edit_settings","edit_sites","create_properties","edit_users","edit_modules","edit_reports","edit_own_email"],"analyst":["install_schema","view_site_list","view_reports"],"viewer":["install_schema","view_site_list","view_reports"],"everyone":["install_schema"]}` | — | — | config only | Which capabilities each user role has, as role => list of capabilities. OWA_ROLE_CAPABILITIES adds capabilities to these roles. |
| `capabilitiesThatRequireSiteAccess` | — | `["view_reports","edit_sites"]` | — | — | config only | The capabilities a user holds only on the sites they have been given access to, rather than on every site. |
| `config_file` | — | — | — | — | config only | The path of the configuration file OWA reads at boot. Defaults to owa-config.php in the OWA directory. |
| `cookie_persistence` | `OWA_COOKIE_PERSISTENCE` | `true` | — | — | config only | Whether the cookies OWA's server sets, such as the login cookie, outlast the browser session. Off makes them session cookies. |
| `cube_rebuild_window_days` | `OWA_CUBE_REBUILD_WINDOW_DAYS` | `7` | — | — | config only | How many recent days of the reporting cube stay in daily partitions that partition-rotate will not merge, so events arriving late for those days are cheap to rebuild. Default 7. |
| `cube_retention_months` | — | — | integer; 1–1200; blank: Same as event data | install, property | database | **Keep reporting data (months)** — How many months reports can show. Shortening it removes older months from reports only: they are rebuilt from the event data if it is lengthened again, as far back as event data is kept. Leave blank to keep as much as event data. |
| `currencyISO3` | — | `USD` | text; Currency is a three-letter ISO 4217 code, such as USD. | install, property | database | **Currency** — The ISO 4217 code revenue is recorded and reported in, such as USD or EUR. A purchase that names no currency is recorded in this one. |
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
| `directory_index_pages` | — | `["index.html","index.htm","index.php","default.htm","default.html","default.aspx","default.asp"]` | — | install | database | The file names a web server serves for a directory, as a list or separated by commas. A page path whose last segment is one of them, in any case, is recorded without it, so /store/index.html and /store are one page. Applies to events recorded after the change; paths already stored keep theirs. |
| `disableAllEndpoints` | `OWA_DISABLE_ALL_ENDPOINTS` | `false` | — | — | config only | When true, turns off every entry point: index.php, log.php, api/index.php, cli.php and install.php. |
| `disabledEndpoints` | `OWA_DISABLED_ENDPOINTS` | `[]` | — | — | config only | Entry points to turn off, by their paths from the install's directory: index.php (the admin and reports), api/index.php (the REST API), log.php, install.php, cli.php. Empty by default. |
| `enableEcommerceReporting` | — | `false` | boolean | install, property | database | **e-commerce Reporting** — Adds e-commerce metrics to reports. |
| `error_log_file` | `OWA_ERROR_LOG_FILE` | (empty) | — | — | config only | The path of OWA's error log. Empty uses a file in owa-data/logs/ named errors_ followed by a hash of the instance. |
| `excluded_ips` | — | (empty) | text | install, profile | database | **Excluded IP Addresses** — Enter a comma-separated list of the IP addresses that you wish to exclude from tracking. |
| `feed_subscription_param` | `OWA_FEED_SUBSCRIPTION_PARAM` | `sid` | — | — | config only | The name, after the ns prefix, of the URL parameter that carries a feed subscriber id. It is removed from page URLs before they are stored. Default sid (owa_sid). |
| `geolocation_lookup` | — | `false` | — | — | config only | Whether OWA resolves a location from each visitor's IP address. Turned on by the Maxmind GeoIP module when it is active. |
| `geolocation_service` | — | (empty) | — | — | config only | Which geolocation service resolves locations. Set to maxmind by the Maxmind GeoIP module. |
| `link_template` | `OWA_LINK_TEMPLATE` | `%s?%s` | — | — | config only | The sprintf format OWA builds its own links with: the URL, then the query string. Default %s?%s. |
| `log_named_users` | — | `true` | boolean | install, profile | database | **Log Requests From Named Users** — Controls the logging of requests made by named users. |
| `log_visitor_pii` | `OWA_LOG_VISITOR_PII` | `true` | — | — | config only | Whether a visitor's identity is stored: the user_id an event carries, and the display name and email address set with setUserName() or sent by a 1.x tracker. Off removes them as a beacon arrives, before it is queued, and from events migrated from 1.x. |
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
| `maxCustomVars` | `OWA_MAX_CUSTOM_VARS` | `5` | — | — | config only | How many numbered custom variables (cv1, cv2 and so on) a beacon may carry. Default 5. |
| `nonce_expiration_period` | `OWA_NONCE_EXPIRATION_PERIOD` | `7200` | — | — | config only | The length, in seconds, of the time window a form nonce is issued for. Default 7200 (2 hours). |
| `notice_email` | — | (empty) | text; Notice E-mail Address is an e-mail address, or several separated by commas. | install, profile | database | **Notice E-mail Address** — The e-mail address new visit announcements are sent to. Separate several with commas. |
| `ns` | `OWA_NS` | `owa_` | — | — | config only | The prefix on OWA's cookie names and on the URL parameters it reads from tracked pages, such as owa_source and owa_state. Default owa_. Changing it orphans every existing cookie and campaign link. |
| `owa_user_agent` | `OWA_USER_AGENT` | `Open Web Analytics Bot master` | — | — | config only | The User-Agent header OWA sends on its own outbound HTTP requests. |
| `partition_detail_months` | `OWA_PARTITION_DETAIL_MONTHS` | `36` | — | — | config only | How many recent months of a partitioned table keep their fine-grained partitions before partition-rotate may merge older ones. Default 36. |
| `partition_max_partitions` | `OWA_PARTITION_MAX_PARTITIONS` | `0` | — | — | config only | The most partitions partition-rotate lets one table hold. 0 uses the built-in ceiling of 400. |
| `public_path` | `OWA_PUBLIC_PATH` | (empty) | — | — | config only | The filesystem path of OWA's public/ directory. Empty uses public/ inside the OWA directory. |
| `public_url` | `OWA_PUBLIC_URL` | (empty) | — | — | config only | The URL of the OWA directory, ending in a slash. Links, assets and tracker URLs are built from it. |
| `query_string_filters` | — | (empty) | text | install, profile | database | **URL Parameters** — URL parameters OWA removes before storing a page's URL, its referring URL and a clicked link's URL, and leaves out of the page query string reports group by. Use it for session, state or personal parameters in your URLs. Campaign tags are still read from a URL before its parameters are removed. Applies to events recorded after a change. Parameter names should be separated by comma. |
| `queue_tracking_events` | `OWA_QUEUE_TRACKING_EVENTS` | `false` | — | install | database | Whether log.php queues each beacon for the drain-tracker-ingest job instead of writing it as it arrives. A collector always queues. The queue is the file queue unless a queue module is configured, such as AWS SQS by OWA_SQS_QUEUE_URL. |
| `raw_retention_months` | — | — | integer; 1–1200; blank: Keep everything | install | database | **Keep event data (months)** — How many months of tracked events to keep. Older months are deleted at the next daily maintenance run and **cannot be recovered**. Reporting data can never reach further back than this. Leave blank to keep everything. |
| `report_wrapper` | `OWA_REPORT_WRAPPER` | `wrapper_default.php` | — | — | config only | The template that wraps OWA's admin and report pages. Default wrapper_default.php. |
| `reserved_words` | `OWA_RESERVED_WORDS` | `{"do":"action"}` | — | — | config only | Request parameters read under another name, as name => alias. By default a parameter named action is read as do. |
| `scheduled_jobs` | `OWA_SCHEDULED_JOBS` | `[]` | — | — | config only | Changes to the scheduled jobs, keyed by job name: a different schedule or params, a job turned off, or a job of your own. |
| `server_role` | `OWA_SERVER_ROLE` | `full` | — | — | config only | What this server does, set by OWA_SERVER_ROLE: full (everything; the default), collector (receives beacons and queues them, with no database), worker (the CLI and the scheduler), console (the admin and report screens) or api (the REST API). A comma list combines roles, such as console,api. |
| `session_length` | `OWA_SESSION_LENGTH` | `1800` | — | — | config only | How long a visitor can be inactive before their next event starts a new session, in seconds. Default 1800 (30 minutes). |
| `spam_detection` | — | `normal` | select; one of `Normal`, `Strict` | install | database | **Spam Detection** — **Normal** blocks requests whose user agent names a robot or crawler. **Strict** also checks that a request looks like it came from the browser it claims to be, from a page of your site, with an ordinary URL. |
| `spam_threshold` | — | `5` | text; Spam Threshold is a number of at least 0.1 with at most one decimal place, or blank. | install | database | **Spam Threshold** — A request whose spam score reaches this number is not recorded. Leave blank to record every request; each one still gets a score. |
| `start_page` | `OWA_START_PAGE` | `base.reportingHome` | — | — | config only | The screen OWA opens after login, and when index.php is requested with no action. Default base.reportingHome. |
| `timezone` | `OWA_TIMEZONE` | `America/Los_Angeles` | timezone | install | database | **Reporting Timezone** — This is the timezone that should be used to generate statistics for a specific time period. **Changing this is not retroactive.** Each request is filed under a calendar day when it is recorded, using the timezone set at that moment. Data already collected keeps the day boundaries it was recorded with, so a change applies only to traffic from this point on — and reports spanning the change will mix the two. Depending on how far the zones are apart, a day boundary can move by up to 21 hours. |
| `tracker_clicks` | — | `true` | boolean | install, property, profile | database | **Track Clicks** — Sends a click event for each click, with the element clicked and where the link led. |
| `tracker_cookie_domain` | — | (empty) | text; Tracker Cookie Domain is a domain name, such as example.com. | install, property | database | **Tracker Cookie Domain** — The domain the tracker’s cookies are set on, such as example.com to share them across its subdomains. Empty uses the page’s own domain. |
| `tracker_download_extensions` | — | `pdf, doc, docx, xls, xlsx, ppt, pptx, csv, txt, rtf, zip, gz, tar, rar, 7z, dmg, pkg, exe, mp3, wav, mp4, mov, avi, wmv, epub, mobi, key, pps, mpeg, mpg, mid, midi, wma` | text; Download File Extensions is a comma-separated list of file extensions, without the dot. | install, property, profile | database | **Download File Extensions** — A click on a link to a file with one of these extensions is a download. Separate them with commas. |
| `tracker_exceptions` | — | `true` | boolean | install, property, profile | database | **Track JavaScript Errors** — Sends an exception event for each uncaught JavaScript error on the page, once per page view for each message, source file and line. The browser's ResizeObserver loop notice is not sent. |
| `tracker_forms` | — | `true` | boolean | install, property, profile | database | **Track Forms** — Sends an event when a visitor starts and when they submit a form. |
| `tracker_honor_privacy_signals` | — | `true` | boolean | install, property, profile | database | **Honor Privacy Signals** — Leaves a browser that sends Do Not Track or Global Privacy Control untracked, and erases OWA’s cookies in it. Off, those browsers are tracked like any other. In some jurisdictions honoring Global Privacy Control is a legal requirement, so turning this off is the site owner’s decision. |
| `tracker_page_views` | — | `true` | boolean | install, property, profile | database | **Track Page Views** — Sends a page view when the page loads. |
| `tracker_route_changes` | — | `false` | boolean | install, property, profile | database | **Track Route Changes** — For single-page applications: sends a page view when the URL changes without a page load. |
| `tracker_scroll` | — | `true` | boolean | install, property, profile | database | **Track Scroll Depth** — Sends one event per page view the visitor scrolls, at the deepest scroll threshold reached. |
| `tracker_scroll_thresholds` | — | `25, 50, 75, 90` | text; Scroll Thresholds is a comma-separated list of percentages from 1 to 100. | install, property, profile | database | **Scroll Thresholds** — The scroll depths, in percent of the page, that a page view's deepest point is reported at. Separate them with commas. |
| `tracker_session_cookie_days` | — | `364` | integer; 0–400 | install, property, profile | database | **Session Cookie Lifetime (days)** — How long the session cookie, which carries a visitor’s session history, lasts after their last visit. 0 ends it when the browser closes. At most 400. |
| `tracker_site_search` | — | `true` | boolean | install, property, profile | database | **Track Site Search** — Sends a search event when a page’s URL carries one of the site search parameters. |
| `tracker_site_search_params` | — | `q, s, search, query, keyword` | text; Site Search Parameters is a comma-separated list of URL parameter names. | install, property, profile | database | **Site Search Parameters** — The URL parameters that carry a search term on your site. Separate them with commas. |
| `tracker_url_fragments` | — | `false` | boolean | install, property, profile | database | **Keep URL Fragments** — Keeps the part of a URL after # in page locations, for sites whose pages are told apart by it. |
| `tracker_visitor_cookie_days` | — | `364` | integer; 0–400 | install, property | database | **Visitor Cookie Lifetime (days)** — How long the visitor cookie lasts after a visitor’s last visit. **0 ends it when the browser closes**: every browser session is then a new visitor, so returning visitors and attribution across visits are mostly lost. At most 400, the longest a browser keeps a cookie. |
| `tracking_url` | `OWA_TRACKING_URL` | (empty) | — | — | config only | Where log.php is reached, ending in a slash, set by OWA_TRACKING_URL: the tracking tags and bundles send beacons there. Empty is the public URL. |
| `trusted_proxies` | `OWA_TRUSTED_PROXIES` | `[]` | — | — | config only | Proxies in front of OWA with public addresses, as a list of IP addresses and CIDR ranges. The client address is the first one, from the right of X-Forwarded-For and the connecting address, that is neither private nor listed here. A server that sends events with the PHP SDK forwards the visitor's address, so it must be listed. Empty by default. |
| `ua-regexes` | `OWA_UA_REGEXES` | (empty) | — | — | config only | The path of a user-agent regexes.php file to parse user agents with. Empty uses the one in ua_regexes_dir if present, otherwise the bundled one. |
| `ua_regexes_dir` | `OWA_UA_REGEXES_DIR` | — | — | — | config only | The directory ua-update-definitions writes refreshed user-agent patterns to, and OWA reads them from. Empty uses owa-data/conf/ua-parser/. Used only when nobody but the owner of OWA's files can write it. |
| `user_id_illegal_chars` | `OWA_USER_ID_ILLEGAL_CHARS` | `[" ",";","'","\"","\|",")","("]` | — | — | config only | Characters a user name may not contain. |
| `wiki_url` | `OWA_WIKI_URL` | `https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki` | — | — | config only | The base URL of the documentation OWA's screens link to. |

### `domstream`

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `record` | `false` | boolean | install, property, profile | database | **Record Page Interactions** — Records pointer movement, clicks and key presses (never the keys) so a visit can be played back. |
| `sample_rate` | `100` | integer; 0–100 | install, property, profile | database | **Recording Sample Rate (%)** — The share of page loads recorded, from 0 to 100. |

### `maxmind_geoip`

| Setting | Constant | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|---|
| `db_edition` | `OWA_MAXMIND_EDITION` | `GeoLite2-City` | select; one of `GeoLite2-City`, `GeoLite2-Country` | install | database | **Database Edition** — City resolves city, region and country. Country resolves only the country and is a fraction of the size, which is the better trade if your reports never go below country level. Changing this changes which file is downloaded and which one is read, together. |
| `db_license_key` | `OWA_MAXMIND_LICENSE_KEY` | (empty) | text | install | database | **Licence Key** — The GeoLite2 databases are free, but MaxMind stopped allowing anonymous downloads at the end of 2019, so fetching one needs a key. Creating a MaxMind account and a key costs nothing. |
| `lookup_method` | `OWA_MAXMIND_LOOKUP_METHOD` | `city_lite_db` | — | install | database | How locations are resolved: city_lite_db reads the local GeoLite2 database, geoip_city_isp_org_web_service queries the MaxMind web service. |
| `ws_license_key` | `OWA_MAXMIND_WS_LICENSE_KEY` | — | — | install | database | The licence key for the MaxMind web service lookup. Also used to download the database when db_license_key is empty. |
| `ws_user_name` | `OWA_MAXMIND_WS_USER_NAME` | — | — | install | database | The MaxMind account id for the web service lookup. |

### `sqs`

| Setting | Constant | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `region` | `OWA_SQS_REGION` | text; An AWS region looks like us-east-1. | install | database | **AWS Region** — The region the tracker-ingest queues live in, such as us-east-1. |

Every module also stores `is_active` and `schema_version`, which the framework manages. Settings that hold OWA's own state, or values derived at boot, are not listed.

<!-- END GENERATED: settings -->

## Constants that are not settings

The constants paired with a setting are in the **Constant** column above. These others are read from `owa-config.php` directly. `owa-config-dist.php` shows most of them.

| Constant | What it does |
|---|---|
| `OWA_DB_SQL_MODE` | The session `sql_mode`. Default `STRICT_ALL_TABLES`. `''` sets the permissive mode; `null` keeps the server's. |
| `OWA_NONCE_KEY`, `OWA_NONCE_SALT`, `OWA_AUTH_KEY`, `OWA_AUTH_SALT` | Secrets for form nonces, login cookies and application passwords. [`reset-secrets`](v2-Command-Line-Interface#reset-secrets) replaces them. |
| `OWA_SECRET` | Salt for the installation-specific hash, which names the default error log file. |
| `OWA_DEBUG` | `true` writes debug lines to OWA's error log, routes PHP's own errors there, and has the tracker log to the browser console. |
| `OWA_LOCALE` | The locale of OWA's user-facing strings. Default English. |
| `OWA_MAXMIND_DATA_DIR` | Where the MaxMind GeoIP databases are kept. Default `owa-data/maxmind/`. |
| `OWA_SQS_QUEUE_URL` | The AWS SQS tracking queue. Setting it activates the AWS SQS module and makes SQS the tracking queue. See [[Server Roles\|v2-Server-Roles#collectors-and-workers-on-aws-sqs]]. |
| `OWA_SQS_REGION`, `OWA_SQS_KEY`, `OWA_SQS_SECRET`, `OWA_SQS_TOKEN` | The queue's AWS region and credentials. The region is read from `OWA_SQS_QUEUE_URL`; `OWA_SQS_REGION` takes precedence over it and over the stored `region`. Without a key and secret, the AWS SDK's default credential chain is used. `OWA_SQS_TOKEN` is the session token of temporary credentials. |

`OWA_SERVER_ROLE`, `OWA_QUEUE_TRACKING_EVENTS`, `OWA_TRACKING_URL`, `OWA_ASSETS_URL` and `OWA_DATA_DIR` are paired with settings, so they are in the table above. The 1.x constants `OWA_QUEUE_EVENTS` and `OWA_USE_STATIC_CONFIG_ONLY` are on [[Server Roles|v2-Server-Roles#1x-constants]].

How to write `OWA_SCHEDULED_JOBS`, which is paired with `scheduled_jobs`, is on [[Scheduled Jobs|v2-Scheduled-Jobs]].
