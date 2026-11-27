> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Features]].

What OWA 2.0 does.

## Tracking

- **A first-party JavaScript tracker**, served from your OWA server. Each Observation Profile has its own **tracking bundle**, which carries the Profile's tag settings, so a setting changed in OWA reaches your pages without editing the tag. See [[Tracking Tag|v2-Tracking-Tag]].
- **Events**: page views, clicks and outbound links, file downloads, scroll depth, form starts and submits, site search, JavaScript errors, engagement time, and in-page route changes for single-page apps. Most are switched on or off per Profile. See [[Event Properties|v2-Event-Properties]].
- **Custom events** with any name and properties, sent with `trackCustomEvent`. See [[Javascript Tracker|v2-Javascript-Tracker]].
- **Ecommerce**: purchases with line items, and refunds. See [[Ecommerce Tracking|v2-Ecommerce-Tracking]].
- **Campaign tracking** from campaign parameters and ad click ids. See [[Campaign Tracking|v2-Campaign-Tracking]].
- **Page interaction recording** for playback, with the Domstream module.
- **Location** from the visitor's IP address, with the MaxMind GeoIP module. See [[MaxMind GeoIP|v2-MaxMind-GeoIP]].
- **Device, browser and operating system** from the user agent.
- Other ways to send events: [[Sending Events|v2-Sending-Events]] and [[Integration Plugins|v2-Integration-Plugins]].

## Privacy

- **Do Not Track and Global Privacy Control** honoured by default, per Profile. Browsers under automation are not tracked.
- **Anonymize IP Addresses**, per Profile.
- **Consent state** recorded on each event with `setConsentState`.
- **Visitor identity** (a user id, name or email address a page sends) can be kept out of storage with `log_visitor_pii`.
- **Visitor cookie lifetime** set per Property, from closing with the browser up to 400 days.
- **Data retention** windows for event data and for each Property's reports. Nothing is deleted unless a window is set. See [[Data Retention|v2-Data-Retention]].

## Spam

Every tracking request gets a **spam score**. One whose score reaches the threshold is not recorded. See [[Spam Detection|v2-Spam-Detection]].

## Reporting

- **Reports of a Property**, covering every Profile in it, with a Property chooser, date range presets and a custom range. See [[Reports|v2-Reports]].
- **Overview** reports of cards, and **detail** reports of a trend chart above a table whose dimension and filters can be changed in place.
- **Any metric by any dimension**. See [[Metrics and Dimensions|v2-Metrics-and-Dimensions]].
- **Realtime**: events as they arrive.
- **Heatmaps** of clicks drawn over the page, and **recordings** with the Domstream module.
- **Custom reports** and **funnels**, each of one Property, private or shared. See [[Custom Reports|v2-Custom-Reports]].
- **Goal events**: a definition on the Property names an event, its conditions, how it counts and its value. See [[Goals|v2-Goals]].
- **Channels and attribution**: source, medium and campaign for every session, a channel from rules an installation can change, and three ways to credit a visit. See [[Channels and Attribution|v2-Channels-and-Attribution]].
- **Custom dimensions** from any property your site sends. See [[Custom Dimensions|v2-Custom-Dimensions]].
- **Ecommerce reports**, per Property.

## Running an installation

- **Organizations, Properties and Profiles**: any number of websites on one OWA server. See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]].
- **Users and roles**, with access granted per Property. See [[User Permissions|v2-User-Permissions]].
- **REST API** for sites, users and reports, signed in with named, revocable [[application passwords|v2-Application-Passwords]]. See [[REST API|v2-REST-API]].
- **Automatic updates**: patch and minor releases download, verify and install themselves, in a window you set. See [[Automatic Updates|v2-Automatic-Updates]].
- **Command line interface** for installing, updating, building reports and maintenance. See [[Command Line Interface|v2-Command-Line-Interface]].
- **Scheduled jobs** from one cron entry. See [[Scheduled Jobs|v2-Scheduled-Jobs]].
- **Reporting cubes**: one reporting table per Property, built from the event table every five minutes. See [[Reporting Cubes|v2-Reporting-Cubes]].
- **Date partitioning** of the event table and the cubes, so old data is dropped a partition at a time. See [[Partitioning|v2-Partitioning]].
- **Server roles**: tracking, admin screens, REST API and scheduled work can run on separate servers, with collectors queueing beacons to AWS SQS. See [[Server Roles|v2-Server-Roles]].
- **System health** and **Reporting cubes** screens, and `cmd=instance-info`, to check on an installation.
- **Notifications** of OWA releases in the admin screens. See [[Notifications|v2-Notifications]].

## Extending OWA

- **Modules** add settings, reports, events, event handlers, scheduled jobs, CLI commands and screens without changing Base. See [[Writing a Module|v2-Writing-a-Module]] and [[Third Party Modules|v2-Third-Party-Modules]].
- **Reports as configuration**: a report is a JSON definition, not code. See [[Report Definitions|v2-Report-Definitions]].
- **Settings** declared by each module, with defaults, scopes and their screen. See [[Settings API|v2-Settings-API]].
- **Event handlers**, **filters**, **entities** and a database layer. See [[Framework Overview|v2-Framework-Overview]].

## Changes from 1.x

These 1.x features are not in 2.0. See [[Changes from 1.x|v2-Changes-from-1.x]] for every difference.

| 1.x feature | In 2.0 |
|---|---|
| RSS and Atom feed request tracking | Removed |
| Ad impression tracking | Removed |
| Resolving the visitor's host name, and the **Domains** report | Removed |
| Robot filtering by user agent (`log_robots`) | Replaced by the spam score |
| Posting tracking events to the REST API | The REST API has no tracking endpoint. Beacons go to `log.php` |
| The **Products**, **Visitor Age** and other 1.x reports listed on [[Upgrading from 1.x\|Upgrading-from-1.x#reports]] | No 2.0 equivalent |
| Action tracking and action groups | Custom events, reported under **Events** |
| The File Cache and Memcached object caches | Removed. Looked-up rows are kept for the request only |
