> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

The features 2.0 adds to 1.14. For everything 2.0 does, see [[Features|v2-Features]]; for what changed or was removed, see [[Changes from 1.x|v2-Changes-from-1.x]].

## Tracking

- **Tracking is managed from OWA.** Each Profile's tracking bundle carries its tag settings, so a setting changed on the [[Tracking tag|v2-Tracking-Tag]] screen reaches your pages without editing the tag. The screen also shows when each kind of event last arrived.
- **New built-in events**: [[scroll depth, form starts and submissions, file downloads, site search, JavaScript errors, engagement time and refunds|v2-Event-Properties]].
- **Single-page apps** are tracked as they change route.
- **[[Custom events|v2-Custom-Events]]** with any properties, and **[[custom dimensions|v2-Custom-Dimensions]]** to report on them.
- **`utm_` campaign parameters and ad click ids**, such as `gclid`, are read from the landing page. See [[Campaign Tracking|v2-Campaign-Tracking]].
- **Revenue in other currencies** is converted at the European Central Bank's daily rates. See [[Currency Conversion|v2-Currency-Conversion]].
- **Global Privacy Control** is honoured, as Do Not Track is. See [[Privacy|v2-Privacy]].
- **[[Spam scoring|v2-Spam-Detection]]**: a request whose score reaches the threshold is not recorded.
- **[[Collector servers|v2-Server-Roles]]** queue tracking to AWS SQS for the main server to record.

## Reports

- **Any metric by any dimension**, read from a [[reporting cube|v2-Reporting-Cubes]] per Property.
- **Reports of a Property**, across every Profile in it. See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]].
- **New report screens**: a navigation rail, overview and detail reports, a table whose dimension and filters change in place, and row actions such as opening a page's heatmap. See [[Reports|v2-Reports]].
- **[[Compare two date ranges|v2-Reports#comparing-two-periods]]**: the previous period or year, by date or by matching weekdays, or a custom range.
- **[[Realtime|v2-Realtime]]**: the visitors active in the last 30 minutes, what they are doing and where they came from.
- **Edit a shipped report**: make your own version of a standard report on a Property, and reset it to the default at any time. See [[Custom Reports|v2-Custom-Reports]].
- **Funnels with event steps**, each with optional conditions. See [[Custom Reports|v2-Custom-Reports#funnel-editor]].
- **[[Goal event definitions|v2-Goals]]**: a trigger event with conditions, counted once per session or on every match.
- **[[Channels and attribution|v2-Channels-and-Attribution]]**: each session gets a channel, and conversions are credited by session, by first visit or by last non-direct visit.

## Running an installation

- **[[Automatic updates|v2-Automatic-Updates]]**: signed patch and minor releases install themselves in a window you choose.
- **The [[MaxMind GeoLite2 database|v2-MaxMind-GeoIP]] refreshes itself** weekly when MaxMind publish a newer one.
- **[[Data retention|v2-Data-Retention]] set on screen**: one window for event data, and one for each Property's reports.
- **[[Application passwords|v2-Application-Passwords]]**: any number per user, each named and revocable.
- **[[REST API v2|v2-REST-API]]**: JSON requests and answers.
- **The System Health and Reporting Cubes screens** show the state of the scheduler, updates and each cube. See [[Troubleshooting|v2-Troubleshooting]].
- **Failed scheduled jobs are retried**, and one-off work runs from a job queue. See [[Scheduled Jobs|v2-Scheduled-Jobs]].

## Extending OWA

- **[[Modules|v2-Writing-a-Module]]** are PSR-4 packages under `extensions/`, kept apart from OWA's own code.
