This is the documentation for the **Open Web Analytics 2.0** server and its **Javascript Tracker**.

## Getting started

- [[Features|Features]]: what 2.0 does
- [[New in 2.0|New-in-2.0]]: the features 2.0 adds to 1.14
- [[Changes from 1.x|Changes-from-1.x]]: the major differences from 1.x, area by area
- [[Technical Requirements|Technical-Requirements]]: the server, PHP, database and browsers 2.0 needs
- [[Installation|Installation]]: a new install from a release or a git checkout
- [[Upgrading from 1.x|Upgrading-from-1.x]]: the migration, how long it takes and what it needs
- [[Configuration|Configuration]]: `owa-config.php`, its constants, and which value wins
- [[Updating|Updating]]: moving a 2.0 install to a newer release
- [[Automatic Updates|Automatic-Updates]]: how 2.0 installs its own patch and minor releases
- [[Update Fetcher|Update-Fetcher]]: the requests an installation makes to the update host, and its User-Agent
- [[Troubleshooting|Troubleshooting]]: install problems, nothing recorded, empty reports
- [[Support|Support]]: where to ask, and reporting a security problem

## How 2.0 stores data

- [[Data Model|Data-Model]]: raw events, the visitor store, the reporting cube, and every other table
- [[Reporting Cubes|Reporting-Cubes]]: how cubes are built, when, and how to check on them
- [[Custom Dimensions|Custom-Dimensions]]: making a value your site sends reportable for a Property
- [[Channels and Attribution|Channels-and-Attribution]]: source, medium, campaign and channel, and how a visit is credited

## Tracking

- [[Tracking Tag|Tracking-Tag]]: the tag, and the tracking bundle each Profile has
- [[Javascript Tracker|Javascript-Tracker]]: every command and option
- [[Sending Events|Sending-Events]]: the tracking tag and the PHP SDK
- [[Event Properties|Event-Properties]]: event types, what each property is and where it is stored
- [[Custom Events|Custom-Events]]: naming, sending and reporting on custom events
- [[Campaign Tracking|Campaign-Tracking]]: tagging links with campaign parameters
- [[Goals|Goals]]: goal event definitions and funnels
- [[Ecommerce Tracking|Ecommerce-Tracking]]: purchases, refunds and what is stored
- [[Tracking Event Pipeline|Tracking-Event-Pipeline]]: from `log.php` to the cube, stage by stage
- [[Integration Plugins|Integration-Plugins]]: WordPress and MediaWiki

## Reporting

- [[Reports|Reports]]: reading a report, the date range and Property chooser, capabilities, and every report OWA ships
- [[Custom Reports|Custom-Reports]]: building, sharing and managing your own reports
- [[Heatmaps and Recordings|Heatmaps-and-Recordings]]: click heatmaps over your pages, and page interaction recordings: turning them on, opening them, what is recorded
- [[Report Widgets|Report-Widgets]]: the widget types and the rules a saved widget is checked against
- [[Report Definitions|Report-Definitions]]: the JSON format of a shipped report
- [[Metrics and Dimensions|Metrics-and-Dimensions]]: every metric and dimension, and how to filter by them
- [[REST API|REST-API]]: routes, credentials, responses and errors
- [[Reporting API|Reporting-API]]: result sets over REST and from PHP

## Running an install

- [[Organizations, Properties and Profiles|Organizations-Properties-and-Profiles]]: the three tiers, and which settings live where
- [[Settings|Settings]]: every setting, its default, constant and scopes
- [[User Accounts|User-Accounts]]: adding, editing and deleting users, signing in, sessions, passwords and resets, and the e-mails an account gets
- [[User Permissions|User-Permissions]]: roles, capabilities and Property access
- [[Application Passwords|Application-Passwords]]: credentials for the REST API, each named and revocable
- [[Command Line Interface|Command-Line-Interface]]: every command and its arguments
- [[Scheduled Jobs|Scheduled-Jobs]]: the one cron entry, and every job it runs
- [[Data Retention|Data-Retention]]: what 2.0 keeps, what prunes it, and the refreshes
- [[Partitioning|Partitioning]]: which tables are partitioned and how the rotate job keeps them
- [[Privacy|Privacy]]: privacy signals, consent, IP addresses, visitor identity, cookies, and where visitor data goes
- [[Spam Detection|Spam-Detection]]: the spam score, the threshold, and what a blocked request leaves behind
- [[Notifications|Notifications]]: the bell, and where its messages come from
- [[Server Roles|Server-Roles]]: splitting an install across servers, collectors on AWS SQS, and the tracking queue
- [[File System Permissions|File-System-Permissions]]: what the web user and the CLI user each need
- [[MaxMind GeoIP|MaxMind-GeoIP]]: the GeoIP database or web service

## Extending OWA

- [[Development|Development]]: a development checkout, the build, code style and static analysis
- [[Testing|Testing]]: PHPUnit, Jest, Playwright and CI
- [[Git and Github|Git-and-Github]]: branches and pull requests
- [[Framework Overview|Framework-Overview]]: boot and the service layer
- [[Writing a Module|Writing-a-Module]]: a module's files, worked through with an example module that adds a settings screen and a report
- [[Settings API|Settings-API]]: reading and writing settings from code
- [[Entities|Entities]]: declaring, loading and saving entities
- [[Database Access|Database-Access]]: drivers, the query builder and table DDL
- [[Schema Updater|Schema-Updater]]: update classes, `up()` and `down()`
- [[Declaring Metrics|Declaring-Metrics]]: `config/metrics.php`
- [[Event Handlers|Event-Handlers]]: listening for events, and adding a tracking event
- [[Filters|Filters]]: every filter 2.0 fires
- [[Third Party Modules|Third-Party-Modules]]: adding a module that does not ship with OWA

## Changes from 1.x

[[Changes from 1.x|Changes-from-1.x]] lists the differences from 1.x, area by area, and [[Upgrading from 1.x|Upgrading-from-1.x]] covers the migration.
