> **This is the documentation for OWA 2.0, which has not been released yet.** For the current release, see [[Home]].
>
> 2.0 pages are named with a `v2-` prefix. The 1.x pages keep their names and stay available after 2.0 ships.

This is the documentation for **Open Web Analytics 2.0** server and its **Javascript Tracker**.

## What changed in 2.0

1.x wrote each kind of event to its own fact table, joined to dimension tables. 2.0 writes every event to one table, then a scheduled job builds a reporting table for each Property from it. Most of the differences you will notice follow from that:

| | 1.x | 2.0 |
|---|---|---|
| Where tracking data goes | A fact table per event type (`owa_request`, `owa_session`, `owa_click`, …) | One table, `owa_event_raw` |
| What reports read | The fact and dimension tables, at request time | A reporting cube per Property, built by the scheduler |
| Cron | Optional | **Required**. Reports are empty until the scheduler has built a cube |
| Tracking tag | One generic `owa.tracker.js` for every site | A tracking bundle per Profile, carrying that Profile's settings |
| What a report covers | One Observation Profile | A Property and every Profile in it. The Profile ID dimension breaks them out |
| Upgrading | Schema updates on the next request or `cmd=update` | A one-time migration of 1.x history, run from the command line |

## Getting started

- [[Changes from 1.x|v2-Changes-from-1.x]]: the major differences from 1.x, area by area
- [[Technical Requirements|v2-Technical-Requirements]]: the server, PHP, database and browsers 2.0 needs
- [[Upgrading from 1.x|Upgrading-from-1.x]]: the migration, how long it takes and what it needs

## How 2.0 stores data

- [[Data Model|v2-Data-Model]]: raw events, the visitor store, and the reporting cube
- [[Reporting Cubes|v2-Reporting-Cubes]]: how cubes are built, when, and how to check on them
- [[Custom Dimensions|v2-Custom-Dimensions]]: making a value your site sends reportable for a Property
- [[Channels and Attribution|v2-Channels-and-Attribution]]: source, medium, campaign and channel, and how a visit is credited

## Tracking

- [[Tracking Tag|v2-Tracking-Tag]]: Profile bundles, and what happens to 1.x tags
- [[Javascript Tracker|v2-Javascript-Tracker]]: every command and option
- [[Event Properties|v2-Event-Properties]]: event types, what each property is and where it is stored

## Reporting

- [[Reports|v2-Reports]]: reading a report, the date range and Property chooser, custom reports and funnels, capabilities, and every report OWA ships
- [[Metrics and Dimensions|v2-Metrics-and-Dimensions]]: every metric and dimension, and how to filter by them

## Running an install

- [[Settings|v2-Settings]]: every setting, its default, constant and scopes
- [[Spam Detection|v2-Spam-Detection]]: the spam score, the threshold, and what a blocked request leaves behind
- [[Command Line Interface|v2-Command-Line-Interface]]: every command and its arguments
- [[Scheduled Jobs|v2-Scheduled-Jobs]]: the one cron entry, and every job it runs
- [[Server Roles|v2-Server-Roles]]: splitting an install across servers, collectors on AWS SQS, and the tracking queue
- [[Application Passwords|v2-Application-Passwords]]: credentials for the REST API, each named and revocable

## Extending OWA

- [[Writing a Module|v2-Writing-a-Module]]: a module's files, worked through with an example module that adds a settings screen and a report

Most reference tables on these pages are generated from the code: settings, commands, jobs, reports, metrics, dimensions, events, properties, tracker commands, table columns, channel rules and site lists among them.

## Not written yet

These 2.0 pages are planned. Until they exist, the 1.x page is the closest reference, and the [[Upgrading from 1.x|Upgrading-from-1.x]] page lists what differs.

| Planned page | 1.x page |
|---|---|
| Installation | [[Installation]] |
| Configuration guide (the settings reference is [[Settings\|v2-Settings]]) | [[Configuration]] |
| Updating | [[Updating]] |
| Campaign Tracking | [[Campaign Tracking]] |
| Goal events | [[Conversion Tracking]] |
| Ecommerce Tracking | [[Ecommerce Tracking]] |
| Data Retention | [[Keeping An Install Healthy]] |
| Partitioning (cube partitions are on [[Reporting Cubes\|v2-Reporting-Cubes]]) | [[Partitioning Fact Tables]] |
| Organizations, Properties and Profiles | [[Organizations, Properties and Profiles\|Organizations-Properties-and-Profiles]] |
| Report definitions (the JSON format of a report) | [[Report Definitions]] |
| REST API (2.0 signs requests in with [[application passwords\|v2-Application-Passwords]] only; the 1.x page's API key and signature are refused) | [[REST API]] |
| Module and template changes for developers | [[Development]] |
