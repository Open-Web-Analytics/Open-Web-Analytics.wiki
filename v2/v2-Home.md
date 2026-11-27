> **This is the documentation for OWA 2.0, which has not been released yet.** For the current release, see [[Home]].
>
> 2.0 pages are named with a `v2-` prefix. The 1.x pages keep their names and stay available after 2.0 ships.

This is the documentation for the **Open Web Analytics 2.0** server and its **Javascript Tracker**.

## Getting started

- [[Features|v2-Features]]: what 2.0 does
- [[Changes from 1.x|v2-Changes-from-1.x]]: the major differences from 1.x, area by area
- [[Technical Requirements|v2-Technical-Requirements]]: the server, PHP, database and browsers 2.0 needs
- [[Installation|v2-Installation]]: a new install from a release or a git checkout
- [[Upgrading from 1.x|Upgrading-from-1.x]]: the migration, how long it takes and what it needs
- [[Configuration|v2-Configuration]]: `owa-config.php`, its constants, and which value wins
- [[Updating|v2-Updating]]: moving a 2.0 install to a newer release
- [[Automatic Updates|v2-Automatic-Updates]]: how 2.0 installs its own patch and minor releases
- [[Update Fetcher|v2-Update-Fetcher]]: the requests an installation makes to the update host, and its User-Agent
- [[Troubleshooting|v2-Troubleshooting]]: install problems, nothing recorded, empty reports
- [[Support|v2-Support]]: where to ask, and reporting a security problem

## How 2.0 stores data

- [[Data Model|v2-Data-Model]]: raw events, the visitor store, the reporting cube, and every other table
- [[Reporting Cubes|v2-Reporting-Cubes]]: how cubes are built, when, and how to check on them
- [[Custom Dimensions|v2-Custom-Dimensions]]: making a value your site sends reportable for a Property
- [[Channels and Attribution|v2-Channels-and-Attribution]]: source, medium, campaign and channel, and how a visit is credited

## Tracking

- [[Tracking Tag|v2-Tracking-Tag]]: the tag, and the tracking bundle each Profile has
- [[Javascript Tracker|v2-Javascript-Tracker]]: every command and option
- [[Sending Events|v2-Sending-Events]]: the tracking tag and the PHP SDK
- [[Event Properties|v2-Event-Properties]]: event types, what each property is and where it is stored
- [[Custom Events|v2-Custom-Events]]: naming, sending and reporting on your own events
- [[Campaign Tracking|v2-Campaign-Tracking]]: tagging links with campaign parameters
- [[Goals|v2-Goals]]: goal event definitions and funnels
- [[Ecommerce Tracking|v2-Ecommerce-Tracking]]: purchases, refunds and what is stored
- [[Tracking Event Pipeline|v2-Tracking-Event-Pipeline]]: from `log.php` to the cube, stage by stage
- [[Integration Plugins|v2-Integration-Plugins]]: WordPress and MediaWiki

## Reporting

- [[Reports|v2-Reports]]: reading a report, the date range and Property chooser, capabilities, and every report OWA ships
- [[Custom Reports|v2-Custom-Reports]]: building, sharing and managing your own reports
- [[Heatmaps and Recordings|v2-Heatmaps-and-Recordings]]: click heatmaps over your pages, and page interaction recordings: turning them on, opening them, what is recorded
- [[Report Widgets|v2-Report-Widgets]]: the widget types and the rules a saved widget is checked against
- [[Report Definitions|v2-Report-Definitions]]: the JSON format of a shipped report
- [[Metrics and Dimensions|v2-Metrics-and-Dimensions]]: every metric and dimension, and how to filter by them
- [[REST API|v2-REST-API]]: routes, credentials, responses and errors
- [[Reporting API|v2-Reporting-API]]: result sets over REST and from PHP

## Running an install

- [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]]: the three tiers, and which settings live where
- [[Settings|v2-Settings]]: every setting, its default, constant and scopes
- [[User Accounts|v2-User-Accounts]]: adding, editing and deleting users, signing in, sessions, passwords and resets, and the e-mails an account gets
- [[User Permissions|v2-User-Permissions]]: roles, capabilities and Property access
- [[Application Passwords|v2-Application-Passwords]]: credentials for the REST API, each named and revocable
- [[Command Line Interface|v2-Command-Line-Interface]]: every command and its arguments
- [[Scheduled Jobs|v2-Scheduled-Jobs]]: the one cron entry, and every job it runs
- [[Data Retention|v2-Data-Retention]]: what 2.0 keeps, what prunes it, and the refreshes
- [[Partitioning|v2-Partitioning]]: which tables are partitioned and how the rotate job keeps them
- [[Privacy|v2-Privacy]]: privacy signals, consent, IP addresses, visitor identity, cookies, and where visitor data goes
- [[Spam Detection|v2-Spam-Detection]]: the spam score, the threshold, and what a blocked request leaves behind
- [[Notifications|v2-Notifications]]: the bell, and where its messages come from
- [[Server Roles|v2-Server-Roles]]: splitting an install across servers, collectors on AWS SQS, and the tracking queue
- [[File System Permissions|v2-File-System-Permissions]]: what the web user and the CLI user each need
- [[MaxMind GeoIP|v2-MaxMind-GeoIP]]: the GeoIP database or web service

## Extending OWA

- [[Development|v2-Development]]: a development checkout, the build, code style and static analysis
- [[Testing|v2-Testing]]: PHPUnit, Jest, Playwright and CI
- [[Git and Github|v2-Git-and-Github]]: branches and pull requests
- [[Framework Overview|v2-Framework-Overview]]: boot and the service layer
- [[Writing a Module|v2-Writing-a-Module]]: a module's files, worked through with an example module that adds a settings screen and a report
- [[Settings API|v2-Settings-API]]: reading and writing settings from code
- [[Entities|v2-Entities]]: declaring, loading and saving entities
- [[Database Access|v2-Database-Access]]: drivers, the query builder and table DDL
- [[Schema Updater|v2-Schema-Updater]]: update classes, `up()` and `down()`
- [[Declaring Metrics|v2-Declaring-Metrics]]: `config/metrics.php`
- [[Event Handlers|v2-Event-Handlers]]: listening for events, and adding a tracking event
- [[Filters|v2-Filters]]: every filter 2.0 fires
- [[Third Party Modules|v2-Third-Party-Modules]]: adding a module that does not ship with OWA

## Changes from 1.x

| | 1.x | 2.0 |
|---|---|---|
| Where tracking data goes | A fact table per event type (`owa_request`, `owa_session`, `owa_click`, …) | One table, `owa_event_raw` |
| What reports read | The fact and dimension tables, at request time | A reporting cube per Property, built by the scheduler |
| Cron | Optional | **Required**. Reports are empty until the scheduler has built a cube |
| Tracking tag | One generic `owa.tracker.js` for every site | A tracking bundle per Profile, carrying that Profile's settings |
| What a report covers | One Observation Profile | A Property and every Profile in it. The Profile ID dimension breaks them out |
| Upgrading | Schema updates on the next request or `cmd=update` | A one-time migration of 1.x history, run from the command line |
| Updates | By hand | Patch and minor releases install themselves, from the scheduler |

See [[Changes from 1.x|v2-Changes-from-1.x]] for every area, and [[Upgrading from 1.x|Upgrading-from-1.x]] for the migration.
