> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Features]].

What you can do with OWA 2.0.

## Track your sites and apps

- **Track any number of websites** from one OWA server, with first-party tracking served from your own domain. See [[Tracking Tag|v2-Tracking-Tag]].
- **Change what is tracked from OWA**, without editing the tag on your pages.
- **See how visitors use your pages**: page views, clicks, outbound links, file downloads, scroll depth, forms, site search, engagement time and JavaScript errors. Single-page apps are tracked as they change route. See [[Event Properties|v2-Event-Properties]].
- **Track anything else** your site does with custom events. See [[Custom Events|v2-Custom-Events]].
- **Measure sales**: purchases, line items and refunds. See [[Ecommerce Tracking|v2-Ecommerce-Tracking]].
- **Measure campaigns** from campaign links and ad click ids. See [[Campaign Tracking|v2-Campaign-Tracking]].
- **Know where visitors are and what they use**: location, device, browser and operating system. See [[MaxMind GeoIP|v2-MaxMind-GeoIP]].
- **Send events from your server** or through a plugin. See [[Sending Events|v2-Sending-Events]] and [[Integration Plugins|v2-Integration-Plugins]].

## Understand the data

- **Standard reports and a dashboard**, with date range presets and a custom range. See [[Reports|v2-Reports]].
- **Build your own dashboards and reports**, and share them. See [[Custom Reports|v2-Custom-Reports]].
- **Explore data** with any of OWA's metrics and dimensions, plus your own custom dimensions. See [[Metrics and Dimensions|v2-Metrics-and-Dimensions]] and [[Custom Dimensions|v2-Custom-Dimensions]].
- **Watch activity as it happens** in the realtime view.
- **See where people click and replay their visits** with click heatmaps and session recordings. See [[Heatmaps and Recordings|v2-Heatmaps-and-Recordings]].
- **Measure conversions** with goals and funnels. See [[Goals|v2-Goals]].
- **Report on sales**: revenue, transactions, average order value and ecommerce conversion rate.
- **See which traffic sources, channels and campaigns bring visitors and conversions.** See [[Channels and Attribution|v2-Channels-and-Attribution]].

## Respect visitors' privacy

- **Keep all data on your own servers.** See [[Privacy|v2-Privacy]].
- **Honour Do Not Track and Global Privacy Control**, on by default.
- **Anonymize IP addresses** per website.
- **Choose how long visitor cookies last**, from the browser session up to 400 days.
- **Keep data only as long as you need it**, with retention windows for events and reports. See [[Data Retention|v2-Data-Retention]].

## Keep reports clean

- **Spam and bot traffic is scored and left out** of your reports. See [[Spam Detection|v2-Spam-Detection]].

## Run it yourself

- **Organize websites** into Organizations, Properties and Profiles. See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]].
- **Give each person the access they need**, with roles and per-Property access. See [[User Permissions|v2-User-Permissions]].
- **Stay up to date automatically**: verified patch and minor releases install themselves in a window you choose. See [[Automatic Updates|v2-Automatic-Updates]].
- **Integrate other systems** through the REST API, with revocable application passwords. See [[REST API|v2-REST-API]].
- **Automate administration** from the command line, and run every background job from one cron entry. See [[Command Line Interface|v2-Command-Line-Interface]] and [[Scheduled Jobs|v2-Scheduled-Jobs]].
- **Scale out tracking** with collector servers that queue to AWS SQS. See [[Server Roles|v2-Server-Roles]].
- **Check on an installation** from the System Health screen. See [[Troubleshooting|v2-Troubleshooting]].

## Extend it

- **Add reports, events, settings, screens and commands** with modules. See [[Writing a Module|v2-Writing-a-Module]].
- **Define reports as configuration** without writing code. See [[Report Definitions|v2-Report-Definitions]].

## Changes from 1.x

These 1.x features are not in 2.0. See [[Changes from 1.x|v2-Changes-from-1.x]] for every difference.

| 1.x feature | In 2.0 |
|---|---|
| RSS and Atom feed request tracking | Removed |
| Ad impression tracking | Removed |
| Resolving the visitor's host name, and the **Domains** report | Removed |
| Robot filtering by user agent (`log_robots`) | Replaced by the spam score |
| Not recording users signed in to OWA (`log_named_users`) | Removed. Use **Excluded IP Addresses** |
| New-visitor e-mails (`announce_visitors`) | Removed |
| Posting tracking events to the REST API | The REST API has no tracking endpoint. Beacons go to `log.php` |
| The **Products**, **Visitor Age** and other 1.x reports listed on [[Upgrading from 1.x\|Upgrading-from-1.x#reports]] | No 2.0 equivalent |
| Action tracking and action groups | Custom events, reported under **Events** |
| The File Cache and Memcached object caches | Removed. Looked-up rows are kept for the request only |
