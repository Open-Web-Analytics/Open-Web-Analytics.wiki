> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Report Definitions|Report-Definitions]].

Most of OWA's reports are JSON files: what the report measures, what it breaks that down by, and the widgets that draw it. A [[custom report|v2-Custom-Reports]] is stored in the same format and held to stricter rules.

## Where a definition lives

A definition is a file in a module's `reports` directory, such as `modules/Base/reports/pages.json`. The module registers it under an id in `registerReports()`:

```php
public function registerReports() {

    $this->registerReport( 'pages', 'reports/pages.json' );
}
```

The id is the report's public name: it is in the report's URL, `index.php?owa_do=base.report&owa_reportId=pages`, and other reports link to it by it. An id another module already holds is refused with a notice.

A report drawn by its own controller is registered with the controller's action and a description in place of the file:

```php
$this->registerReport( 'domstreams', [
    'controller'  => 'domstream.reportDomstreams',
    'description' => 'Session recordings, one row per recording and newest first, with its length and its counts of clicks and key presses.',
] );
```

The file is read and checked each time the report is opened, not at registration. A definition that [fails the check](#what-the-loader-refuses) is not drawn: the reader gets "The page could not be found." with a 500, and the error log gets the reason, as `No controller for action "base.report:<id>" (500): <reason>`.

## An example

`modules/Base/reports/document.json`, **Page Detail**, abridged:

```json
{
    "title": "Page Detail: ",
    "description": "Page views and sessions for one page over the period, and the pages viewed before and after it.",
    "titleSuffix": "{pagePath}",
    "params": {
        "pagePath": {}
    },
    "metrics": [ "sessions", "pageViews" ],
    "widgets": [
        {
            "type": "trend",
            "id": "trend",
            "container": "trend-chart",
            "chartMetric": "pageViews",
            "query": { "dimensions": [ "date" ], "sort": [ { "name": "date" } ] },
            "dimensionFilters": [
                { "dimension": "pagePath", "fromParam": "pagePath" }
            ]
        },
        {
            "type": "grid-card",
            "id": "nextPages",
            "container": "next-pages",
            "title": "Next Pages",
            "colspan": 6,
            "query": {
                "metrics": [ "pageViews" ],
                "dimensions": [ "nextPagePath" ],
                "sort": [ { "name": "pageViews", "descending": true } ]
            },
            "dimensionFilters": [
                { "dimension": "pagePath", "fromParam": "pagePath" }
            ],
            "link": {
                "linkColumn": "nextPagePath",
                "template": { "do": "base.report", "reportId": "document", "pagePath": "%s" },
                "valueColumns": "nextPagePath",
                "except": [ "(exit)" ]
            }
        }
    ]
}
```

## Top-level keys

| Key | |
|---|---|
| `title` | **Required.** The report's heading |
| `description` | One sentence saying what the report shows. The list under [Reports OWA ships](#reports-owa-ships) is generated from it |
| `titleSuffix` | Added after the title, usually naming what a detail report is of |
| `params` | The request [parameters](#parameters) the report reads |
| `metrics` | A list of the metrics every widget measures unless its own query names others. A report with `metrics` is drawn once |
| `metricSets` | Which [metric sets](#metric-sets) the report offers, when it declares no `metrics` |
| `widgets` | [What the report draws](#widgets), in order |
| `settings` | `dimensionFilters` and `metricFilters`, the [filters on every widget](#filters) |
| `deprecated` | `{ "message": "…" }`: a notice drawn above the widgets, for a report that is kept but no longer receives data |
| `capability` | The capability a reader needs to open the report, in place of `view_reports`. A saved custom report cannot declare one |

Any other key is refused, by name. `title`, `titleSuffix`, `description` and each widget's `title` are translated into the reader's locale.

## Parameters

```json
"params": { "pagePath": {}, "ad": { "lowercase": true } }
```

A declared parameter is read from the request (`owa_pagePath`, or `pagePath`) and can be used as `{pagePath}` in `title`, `titleSuffix`, `metrics`, `deprecated`, a widget, `metricSets` and `settings`. `{name}` is replaced by the value and nothing else is evaluated. The only option is `lowercase`, which lowercases the value.

A parameter that a filter reads with `fromParam` is required: a request without it is refused with a 400, and the log says `is filtered on pagePath, which the request did not supply`. A parameter read only by the title is optional.

## Filters

A filter narrows the rows a report or a widget reads. `dimensionFilters` and `metricFilters` are lists of parts, as the [[Reporting API|v2-Reporting-API#filters]] takes them:

```json
"settings": {
    "dimensionFilters": [
        { "dimension": "attributedCampaign", "operator": "notEmpty" },
        { "dimension": "attributedCampaign", "operator": "!~", "value": "^[(](direct|organic|ai-agent|referral)[)]$" }
    ]
}
```

| Key | |
|---|---|
| `dimension`, or `metric` in `metricFilters` | **Required.** The dimension or metric to test |
| `operator` | Any operator on [[Reporting API\|v2-Reporting-API#filters]], or `empty` (is not set) or `notEmpty` (has a value). `==` when absent |
| `value` | A literal value, used as written |
| `fromParam` | A declared parameter whose value is the value |

A part needs `value` or `fromParam`, and `empty` and `notEmpty` take neither. Filters are checked as the Reporting API checks them, in the same words.

**A widget's filters are added to the report's; they never replace them.** A widget with `dimensionFilters` or `metricFilters` of its own gets the report's and its own, joined. Filters written inside a widget's `query` are refused, and so is a `constraints` key anywhere.

`dimensionFilters` and `metricFilters` are the only keys of `settings` that OWA reads.

## Metric sets

A report with no `metrics` is drawn once per metric set the Property offers, as tabs:

<!-- BEGIN GENERATED: report-metric-sets -->

| Tab | Shown when | Metrics |
|---|---|---|
| **Site Usage** | Always | Sessions, Engagement Rate, Pages Per Session, Average Engagement Time Per Session, Total Users |
| **Goals** | The Property has an active goal event definition | Sessions, Goal Events, Goal Value, Goal Events Per Session |
| **Ecommerce** | **e-commerce Reporting** is on for the Property | Sessions, Transactions, Revenue, Revenue Per Session, Average Order Value, Ecommerce Conversion Rate |

<!-- END GENERATED: report-metric-sets -->

Their keys are `site_usage`, `goals` and `ecommerce`. `metricSets` narrows or reorders them, or replaces them:

| Form | |
|---|---|
| A list of keys, `[ "ecommerce", "site_usage" ]` | Those of the Property's sets, in this order. A key the Property does not offer is skipped |
| An object, `{ "roi": { "label": "ROI", "metrics": [ "transactionRevenue", "sessions" ], "chartMetric": "transactionRevenue" } }` | This report's own sets. Each needs `label` and `metrics`; `chartMetric` is optional |

`metrics` and `metricSets` cannot both be declared. A widget's `metricSets`, a list of set keys, draws it only on those tabs.

## Metrics: a widget's query replaces

A widget measures the report's `metrics`, or the current metric set's, unless its `query` names `metrics`, which replace them. The rule for both: **a key inside `query` replaces that query parameter; a key on the widget itself (`dimensionFilters`, `metricFilters`) adds to the report's.**

## Widgets

Each widget draws one thing. The keys every type takes:

| Key | |
|---|---|
| `type` | **Required.** See the types below |
| `id` | The widget's name in the page; also its `data-ui="widget:<id>"` hook. Letters, digits and `_` are kept, anything else becomes `_` |
| `container` | The element id the widget draws into. Defaults to `id` |
| `query` | The widget's result set request: `metrics`, `dimensions` and `sort` as lists, `resultsPerPage` and any other parameter on [[Reporting API\|v2-Reporting-API]] but filters. Merged over the report's metrics and filters |
| `dimensionFilters`, `metricFilters` | Added to the [report's](#filters) |
| `title` | The widget's name, drawn as its heading |
| `showTitle` | `false` keeps a named widget's heading off. Drawn by default when there is a `title` |
| `colspan` | Width, out of 12 columns |
| `rowspan` | Height in rows, 1 to 6 |
| `metricSets` | The metric set keys this widget is drawn for. All of them by default |
| `more` | `{ "reportId": "…", "label": "…" }`: a link to the full report. Beside the heading, or at the foot of a table card or an untitled widget. The label defaults to "View Full Report", or "Full report" on a card |

A widget with no `colspan` takes its type's default: 3 columns for a `grid-card`, 6 for a `trend-card`, 12 for the rest. A span over 12 is drawn as 12.

### Types

The types the [[report editor|v2-Report-Widgets]] offers are `grid`, `grid-card`, `pie`, `trend`, `trend-card` and `metric-boxes`. A definition can also use `report-links` and `heatmap-link`. Any other type is refused.

| Type | Keys of its own |
|---|---|
| `trend`, `trend-card` | A `trend-card` measures only its own `query.metrics`, never the report's or a metric set's. `chartMetric`: the metric the chart plots. A `trend` without one, and without one from its metric set, draws its boxes and no chart; a `trend-card` charts its first metric. `showMetricBoxes`: `false` draws the chart alone. `showBreakdownGrid`: `false` drops the table under a broken-out trend. `breakdownRows`: that table's rows, 25 by default. `plotGridRows`: `false` stops this trend drawing a line per row of the report's first `grid` |
| `grid`, `grid-card` | `link`, `excludeColumns`, `formatters`, `rowActions` and `compare`, below |
| `pie` | `chartMetric`: the metric whose share is drawn. `valueLabels`: a map of raw dimension value to the text shown, such as `{ "1": "New", "0": "Returning" }` |
| `metric-boxes` | `boxWidth`: a CSS width for each box. With one metric and no `showTitle`, the `title` is drawn inside the box |
| `report-links` | `links`: a list of `{ "reportId", "label", "description", "params" }`. `reportId` and `label` are required; `params` is a flat map of parameter name to value, carried to the target |
| `heatmap-link` | `pagePath`: draws a link that opens that page's heatmap overlay |

A trend's first dimension is its x axis, `date` in every shipped report; a second dimension draws a line per value, the six largest. When the period is a single day, a trend by `date` is drawn by `dateHour`.

A `grid-card` without `resultsPerPage` shows 10 rows.

### Table keys

| Key | |
|---|---|
| `link` | `{ "linkColumn", "template", "valueColumns", "except" }`: makes `linkColumn`'s values links. Each `%s` in `template` is filled, in order, from the row's `valueColumns` (a name, or a list). A row whose value is in `except` is not linked |
| `excludeColumns` | A **list** of column names fetched but not shown |
| `formatters` | A map of column name to a formatter name. The one formatter is `attributionList` |
| `rowActions` | A list of row action names. See below |
| `compare` | `false` keeps the report's comparison period out of this widget |

### Row actions

`rowActions` names what a row's **Actions** menu offers. A definition names actions and never their targets.

<!-- BEGIN GENERATED: report-row-actions -->

| Action | Opens | Needs first dimension | Offered on |
|---|---|---|---|
| **Heatmap** (`heatmap`) | The page itself, in a new window, with its clicks drawn over it. | `pagePathPlusQuery` | **Pages** |
| **Heatmap** (`pathHeatmap`) | The page at the path, in a new window, with the clicks of every query string of it drawn over it. | `pagePath` | **Content Overview**: the **Pages** card, **Dashboard**: the **Top Content** card, **Pages** |
| **Element clicks** (`clicks`) | Dom Clicks for the page's path: clicks by element id and tag. | — | **Content Overview**: the **Pages** card, **Dashboard**: the **Top Content** card, **Pages** |
| **Previous and next pages** (`paths`) | Page Detail for the page's path: its page views and sessions, and the pages viewed before and after it. | — | **Content Overview**: the **Pages** card, **Dashboard**: the **Top Content** card, **Pages** |
| **Recordings** (`recordings`) | Recordings, filtered to the page's path. | — | **Content Overview**: the **Pages** card, **Dashboard**: the **Top Content** card, **Pages**. Needs the Domstream module |

<!-- END GENERATED: report-row-actions -->

A module adds actions through the `report_row_actions` filter; the Domstream module adds `recordings` this way. A name nothing registers, such as a module's while it is off, is left out of the menu. The `report_links` filter does the same for a `report-links` widget's links, given the links, the report id and the widget id.

## What a widget must satisfy

A custom report is checked when it is saved and each time it is opened. A widget is refused, with the message shown in the editor, when it breaks one of these:

| Rule | Message |
|---|---|
| A known type | `Widget <n> has an unknown widget type "…". Types: …` |
| Metrics and dimensions that exist, including the Property's [[custom dimensions\|v2-Custom-Dimensions]] | `Widget <n> names "…", which is not a known metric.` (or `dimension`) |
| At least one metric | `Widget <n> names no metrics.` |
| At most six metrics; at most four dimensions, eight on a **Table** | `Widget <n> names 7 metrics; the most is 6.` |
| A table card or share chart has exactly one metric and one dimension | `Widget <n> is a Share chart, which draws one metric. This one names 2 metrics.` |
| A trend is over **Date** first | `Widget <n> is a Trend chart, which is always over date; this one starts with "…".` |
| A trend adds at most one dimension, a trend card none | `Widget <n> is a Trend chart: one metric over date and at most one more dimension. This one names 2 more.`, or `Widget <n> is a Trend card: one metric over date and no other dimension. This one names 1 more.` |
| A trend is not broken out by time | `Widget <n> cannot be broken out by "…": time is already its axis.` |
| A chart's metric is one of the widget's metrics | `Widget <n> charts …, which it does not measure. Its metrics: ….` |
| Rows link to a registered report about the row's dimension | `Widget <n> links to report "…", which is not registered.` |
| The full report link goes to a registered report that shows something this widget shows | `Widget <n> has a full-report link to "…", which shows nothing this widget shows.` |
| Sorts on a metric or dimension | `Widget <n> sorts on "…", which is not a metric or a dimension.` |
| Filters that name a metric or dimension, with an operator and a value | The filter's own message |

A report saved before an upgrade can break a rule it met when it was made, for example by naming a dimension that was since renamed. It is listed with **Can't be drawn**, and opening it shows `This saved report cannot be drawn: … Edit the report to fix it.`

## Reports OWA ships

The reports below are listed in the order the navigation shows them. Most are defined as JSON files, in the format above; **Realtime** and **Recordings** are not.

"The Property's metric sets" means the report has the tabs described under [Metric sets](#metric-sets).

> The tables below are generated from the code. To change one, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: reports -->

### Dashboard

| Report | Id | What it shows | Groups by | Metrics | Filters |
|---|---|---|---|---|---|
| Dashboard | `dashboard` | The Property's users, page views and engagement, with its top events, pages, channels, sources and visits. | `eventName`, `newVsReturning`, `attributedChannel`, `pagePath`, `sessionSource`, `sessionStartTime`, `ipAddress`, `landingPage`, `sessionSourceMedium`, `city`, `country`, `priorSessionCount` | `sessions`, `totalUsers`, `pageViews`, `pageViewsPerSession`, `engagementRate`, `averageEngagementTimePerSession`, `eventCount` | — |

### Realtime

| Report | Id | What it shows | Groups by | Metrics | Filters |
|---|---|---|---|---|---|
| Realtime | `realtime` | Activity on the Property in the last thirty minutes, read from incoming events as they arrive and refreshed while the page is open. | — | — | — |

### Traffic

| Report | Id | What it shows | Groups by | Metrics | Filters |
|---|---|---|---|---|---|
| Traffic | `traffic` | Where sessions came from: channels, campaigns, sources, referring sites and landing pages. | `landingPage`, `attributedChannel`, `attributedCampaign`, `attributedSourceMedium`, `sessionSource` | `sessions`, `totalUsers` | — |
| Channels | `channels` | Sessions by the channel of their attributed source: Direct, Organic Search, Referral, Paid Search and the rest. | `attributedChannel` | The Property's metric sets | — |
| Search Terms | `keywords` | Sessions from organic search by the search terms that brought them and the search engine. | `sessionSearchTerms`, `sessionSource` | The Property's metric sets | `sessionChannel` is `Organic Search` |
| User Acquisition | `user-acquisition` | New and total users by the channel and source / medium that first acquired them. | `firstChannel`, `firstSourceMedium` | `newUsers`, `totalUsers`, `sessions` | — |
| Search Engines | `search-engines` | Sessions from organic search, by search engine. | `sessionSource` | The Property's metric sets | `sessionChannel` is `Organic Search` |
| Referring Web Sites | `referring-sites` | Sessions referred by other web sites, by referring host. | `sessionSource` | The Property's metric sets | `sessionMedium` is `referral` |
| Campaigns | `campaigns` | Sessions by attributed campaign, for sessions credited to a campaign. | `attributedCampaign`, `attributedSourceMedium` | The Property's metric sets | `attributedCampaign` is not empty; `attributedCampaign` does not match the regular expression `^[(](direct\|organic\|ai-agent\|referral)[)]$` |
| Ad Performance | `ads` | Sessions by the ad of their attributed source, for sessions credited to an ad. | `attributedAd` | The Property's metric sets | `attributedAd` is not empty |
| Model Comparison | `model-comparison` | Goal events, their value, transactions and revenue credited to the channel that first acquired the user, beside the channel credited by the last touch in the attribution window. | `firstChannel`, `attributedChannel` | `goalEvents`, `goalValue`, `transactions`, `transactionRevenue` | — |
| Creative Performance | `creative-performance` | Sessions by attributed ad and the landing page it led to, for sessions credited to an ad. | `attributedAd`, `landingPage` | The Property's metric sets | `attributedAd` is not empty |

### Visitors

| Report | Id | What it shows | Groups by | Metrics | Filters |
|---|---|---|---|---|---|
| Visitors | `visitors` | Users, new users and sessions, by new or returning, device, country, browser, operating system and number of prior sessions. | `newVsReturning`, `deviceType`, `priorSessionCount`, `country`, `browserType`, `osType` | `totalUsers`, `newUsers`, `sessions` | — |
| Geo-location | `geolocation` | Sessions by the visitor's country. | `country` | The Property's metric sets | — |
| Languages | `languages` | Sessions by the browser's language. | `language` | The Property's metric sets | — |
| Visitor Loyalty | `visitors-loyalty` | Sessions by how many sessions the visitor had before. | `priorSessionCount` | The Property's metric sets | — |
| Device Types | `devices` | Sessions by device type: desktop, mobile or tablet. | `deviceType` | The Property's metric sets | — |
| Screen Resolutions | `screen-resolutions` | Sessions by screen resolution. | `screenResolution` | The Property's metric sets | — |
| Browser Types | `browsers` | Sessions by browser, without its version. | `browserType` | The Property's metric sets | — |
| Operating Systems | `os` | Sessions by operating system, without its version. | `osType` | The Property's metric sets | — |
| Latest Visits | `latest-visits` | Visits, the most recent first: when each started, the visitor's address, landing page, source / medium, location and number of prior sessions. | `sessionStartTime`, `ipAddress`, `landingPage`, `sessionSourceMedium`, `city`, `country`, `priorSessionCount` | `sessions`, `pageViewsPerSession` | — |
| Events | `events` | Every event recorded on the Property by name, with its count and the sessions and users that raised it. | `eventName` | `eventCount`, `sessions`, `totalUsers` | — |

### Content

| Report | Id | What it shows | Groups by | Metrics | Filters |
|---|---|---|---|---|---|
| Content | `content` | What was viewed: top pages, the elements clicked on them, and the pages sessions started and ended on. | `pagePath`, `domElementId`, `landingPage` | `sessions`, `pageViews`, `pageViewsPerSession`, `eventCount`, `exits` | — |
| Pages | `pages` | Page views and sessions by page path, every query string of a path counted as that path. Each page leads to its heatmap, its element clicks, its recordings and the pages before and after it. | `pagePath` | `pageViews`, `sessions` | — |
| Page Types | `page-types` | Sessions and page views by content group. | `contentGroup` | `sessions`, `pageViews` | — |
| Entry Pages | `entry-pages` | Sessions by landing page, with bounce and engagement rates. | `landingPage` | `sessions`, `bounceRate`, `engagementRate` | — |
| Exit Pages | `exit-pages` | The pages sessions ended on, with exits and exit rate. | `pagePath` | `pageViews`, `exits`, `exitRate` | — |
| Clicks | `clicks` | Click events by page and by the id of the element clicked. | `pagePath`, `domElementId` | `eventCount` | `eventName` is `click` |
| Scroll Depth | `scroll-depth` | How far down page views were scrolled, across the Property and by page: each page view that scrolled counts once, at the deepest threshold it reached, with the users who scrolled. | `scrollDepth`, `pagePath` | `eventCount`, `scrolledUsers` | `eventName` is `scroll`; `isDeepestScroll` is `1` |
| Site Search | `site-search` | What visitors searched the Property's sites for, as searches and as the sessions that searched. | `searchTerm` | `eventCount`, `sessions` | `eventName` is `view_search_results` |
| Recordings | `domstreams` | Session recordings, one row per recording and newest first, with its length and its counts of clicks and key presses. | — | — | — |
| Forms | `forms` | Forms started and submitted, across the Property and by the page the form was on, with the share of starts that were submitted. | `pagePath` | `formStarts`, `formSubmits`, `formSubmitRate` | `eventName` matches the regular expression `^form_(start\|submit)$` |

### Ecommerce

| Report | Id | What it shows | Groups by | Metrics | Filters |
|---|---|---|---|---|---|
| Ecommerce | `ecommerce` | Transactions, revenue and e-commerce conversion rate, with revenue by channel, the top orders and revenue by attributed source. | `attributedChannel`, `transactionId`, `attributedSource` | `sessions`, `transactions`, `transactionRevenue`, `ecommerceConversionRate`, `revenuePerSession`, `revenuePerTransaction` | — |
| Revenue | `revenue` | Transaction revenue by day, and by attributed channel. | `attributedChannel` | `transactionRevenue` | — |
| Transactions | `transactions` | Each transaction by order id, with its revenue, tax, shipping and refunds. | `transactionId` | `transactions`, `transactionRevenue`, `netRevenue`, `revenuePerTransaction`, `taxRevenue`, `shippingRevenue`, `refunds`, `refundAmount`, `sessions`, `revenuePerSession`, `ecommerceConversionRate` | — |
| Average Order Value | `avg-order-value` | Average revenue per transaction, by day, and by attributed channel. | `attributedChannel` | `revenuePerTransaction` | — |
| Conversion Rate | `ecommerce-conversion-rate` | The share of sessions with a transaction, by day, and by attributed channel. | `attributedChannel` | `sessions`, `ecommerceConversionRate` | — |

### Goals

| Report | Id | What it shows | Groups by | Metrics | Filters |
|---|---|---|---|---|---|
| Goals | `goals` | Goal events, their value and goal events per session, by day, and each goal event's count and value by channel. | `eventName`, `attributedChannel` | `sessions`, `goalEvents`, `goalValue`, `goalEventsPerSession`, `totalUsers` | — |

### Reached from other reports

These reports have no navigation entry. They open from a row or link in another report.

| Report | Id | What it shows | Groups by | Metrics | Filters | Linked from |
|---|---|---|---|---|---|---|
| Page Detail | `document` | Page views and sessions for one page over the period, and the pages viewed before and after it. | `previousPagePath`, `nextPagePath` | `sessions`, `pageViews` | the `pagePath` URL parameter | `content`, `dashboard`, `entry-pages`, `exit-pages`, `pages` |
| Dom Clicks | `dom-clicks` | Clicks on one page, by the id and tag of the element clicked. | `domElementId`, `domElementTag` | `eventCount` | `pagePath` is the `pagePath` URL parameter; `eventName` is `click` | `content`, `dashboard`, `pages` |
| Sources | `sources` | Sessions by attributed source and medium. | `attributedSourceMedium` | The Property's metric sets | — | `traffic` |

<!-- END GENERATED: reports -->

## What the loader refuses

A definition is checked each time the report is opened. These messages are written to the error log:

| Message | |
|---|---|
| `a report definition must be an object` | |
| `a report definition needs a "title"` | |
| `unknown key(s) …; a report definition may use …` | A top-level key not in the table above |
| `"description" must be a string`, `"settings" must be an object`, `"params" must be an object of parameter name => options` | |
| `widget <n> needs a "type"` | |
| `widget <n>: "<type>" is not a widget type; the types are trend, trend-card, metric-boxes, pie, report-links, heatmap-link, grid, grid-card` | |
| `widget <n> has a "more" link with no reportId` | |
| `widget <n>: "rowActions" must be a list of action names` | |
| `widget <n>: "compare" can only be false` | |
| `widget <n>: "excludeColumns" must be a list of column names` | |
| `widget <n>: "<name>" is not a formatter this grid implements; it has attributionList` | |
| `widget <n>: "valueLabels" must map a dimension value to a label` | And a label that is not a string |
| `widget <n> puts "dimensionFilters" inside "query", …` | And `metricFilters` or `constraints` |
| `"constraints" is not a key: filters are "dimensionFilters" and "metricFilters"` | Prefixed `widget <n>: ` for a widget's |
| `dimensionFilters: Filter <n> names no dimension.`, and each message of the [[Reporting API\|v2-Reporting-API#filters]]'s check | For the report's filters or, prefixed `widget <n>: `, a widget's |
| `the filter on "<dimension>" reads the undeclared parameter "<name>"` | |
| `metrics=<value>: Not a list of metric names.`, `sort: Sort <n> is not an object.`, and the other messages of the query's own check | A `metrics`, `dimensions` or `sort` that is not a list of the form the Reporting API takes; prefixed `widget <n>: ` or `metric set "<key>": ` |
| `report link <n> needs a "reportId"` (or `"label"`), and `params` that are not a flat map of scalars | |
| `a report-links widget with no links renders an empty list` | |
| `"deprecated" must be an object with a "message"`, `a deprecation notice needs a "message" saying what changed` | |
| `"metricSets" must be a non-empty list …`, `metric set "<key>" needs a "label" and "metrics"; …` | |
| `"metrics" and "metricSets" cannot both be declared: …` | |

A definition is not checked for metric and dimension names when it is opened; an unknown name fails the widget's query instead, with `"<name>" cannot be queried here.` A [custom report](#custom-reports) is checked for them when it is saved.

## Custom reports

A [[custom report|v2-Custom-Reports]] built in the report editor is stored in this format, as JSON, in the `definition` column of `owa_custom_report`. Its `title` is the report's name. A funnel is a row of the same table whose definition is its steps. There is no REST route for custom reports; each widget's data is an ordinary [[result set|v2-Reporting-API]], which `POST base/v2/reports` also answers.

| Column | Holds |
|---|---|
| `name` | The report's name |
| `user_id` | The author |
| `property_id` | The Property it belongs to |
| `report_type`, `visualization_type` | `report`, or `visualization` with `funnel` |
| `is_shared` | Whether it is in everyone's list |
| `definition` | The definition |
| `replaces`, `replaces_hash` | On a user's own version of a shipped report: the report's id, and the SHA-256 of the shipped definition it was made from |

Which users starred which report is in `owa_custom_report_favorite`.

A custom report's definition is checked when it is saved, each time it is opened, and each time the Custom Reports list is drawn. It is held to the rules above, and also:

| Rule | Message |
|---|---|
| A name, and a definition | `A custom report needs a name and at least one widget.` |
| One to ten widgets | `A report needs at least one widget.`, `A report has at most 10 widgets; this one has 11.` |
| Each widget's rules | See [What a widget must satisfy](#what-a-widget-must-satisfy) |
| Every metric and dimension resolves for the report's Property, its [[custom dimensions\|v2-Custom-Dimensions]] included | `Widget 2 names "…", which is not a known dimension.` |
| Its `settings` hold only `dimensionFilters`, the filter every widget applies, by dimensions that resolve and reading no URL value | `A saved report's settings take only dimensionFilters; this one has …` |

A **Table** is always saved at full width. A report that fails these checks when it is opened is drawn as `This saved report cannot be drawn: … Edit the report to fix it.`

See also [[Report Widgets|v2-Report-Widgets]] · [[Custom Reports|v2-Custom-Reports]] · [[Reports|v2-Reports]] · [[Writing a Module|v2-Writing-a-Module]] · [[Reporting API|v2-Reporting-API]]

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| `headline` on a trend | Not read. The trend's boxes and chart carry the figures |
| `browser-badge` | Not drawn |
| `view` and `subview` | Refused as unknown keys. Every definition is drawn by the same renderer |
| A metric set per goal group | One **Goals** set, shown when the Property has an active goal event definition |
| Metrics in one widget must share a fact table | Any metrics combine in one widget |
