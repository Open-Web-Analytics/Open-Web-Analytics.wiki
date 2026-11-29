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

The file is read and checked each time the report is opened, not at registration. A definition that fails the check is not drawn: the reader gets "The page could not be found." with a 500, and the error log gets the reason, as `No controller for action "base.report:<id>" (500): <reason>`. See [What the loader refuses](#what-the-loader-refuses).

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
    "metrics": "sessions,pageViews",
    "widgets": [
        {
            "type": "trend",
            "id": "trend",
            "container": "trend-chart",
            "chartMetric": "pageViews",
            "query": { "dimensions": "date", "sort": "date" },
            "constraints": [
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
                "metrics": "pageViews",
                "dimensions": "nextPagePath",
                "sort": "pageViews-"
            },
            "constraints": [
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
| `description` | One sentence saying what the report shows. The report list on [[Reports\|v2-Reports#reports-owa-ships]] is generated from it |
| `titleSuffix` | Added after the title, usually naming what a detail report is of |
| `params` | The request parameters the report reads. See [Parameters](#parameters) |
| `metrics` | Comma-separated metrics every widget measures unless its own query names others. A report with `metrics` is drawn once |
| `metricSets` | Which metric sets the report offers, when it declares no `metrics`. See [Metric sets](#metric-sets) |
| `widgets` | What the report draws, in order. See [Widgets](#widgets) |
| `settings` | `constraints`, the filter on every widget. See [Constraints](#constraints) |
| `deprecated` | `{ "message": "…" }`: a notice drawn above the widgets, for a report that is kept but no longer receives data |
| `capability` | The capability a reader needs to open the report, in place of `view_reports`. A saved custom report cannot declare one |

Any other key is refused, by name. `title`, `titleSuffix`, `description` and each widget's `title` are translated into the reader's locale.

## Parameters

```json
"params": { "pagePath": {}, "ad": { "lowercase": true } }
```

A declared parameter is read from the request (`owa_pagePath`, or `pagePath`) and can be used as `{pagePath}` in `title`, `titleSuffix`, `metrics`, `deprecated`, a widget, `metricSets` and `settings`. `{name}` is replaced by the value and nothing else is evaluated. The only option is `lowercase`, which lowercases the value.

A parameter that a constraint reads with `fromParam` is required: a request without it is refused with a 400, and the log says `is constrained on pagePath, which the request did not supply`. A parameter read only by the title is optional.

## Constraints

A constraint narrows the rows a report or a widget reads. Write it as a list of parts:

```json
"settings": {
    "constraints": [
        { "dimension": "attributedCampaign", "operator": "notEmpty" },
        { "dimension": "attributedCampaign", "operator": "!~", "value": "^[(](direct|organic|ai-agent|referral)[)]$" }
    ]
}
```

| Key | |
|---|---|
| `dimension` | **Required.** The dimension, or metric, to test |
| `operator` | Any operator on [[Metrics and Dimensions\|v2-Metrics-and-Dimensions#filtering-by-a-dimension-or-a-metric]], or `empty` (is not set) or `notEmpty` (has a value). `==` when absent |
| `value` | A literal value, used as written |
| `fromParam` | A declared parameter whose value is the value. It is escaped for the constraint string and URL-encoded |

A part needs `value` or `fromParam`, and `empty` and `notEmpty` take neither. `constraints` may instead be a plain constraints string, such as `"eventName==click"`, which is used as written after `{name}` replacement.

**A widget's constraints are added to the report's; they never replace them.** A widget with `constraints` of its own gets the report's and its own, joined. `constraints` written inside a widget's `query` is refused.

`constraints` is the only key of `settings` that OWA reads.

## Metric sets

A report with no `metrics` is drawn once per metric set the Property offers, as tabs:

<!-- BEGIN GENERATED: report-metric-sets -->

| Tab | Shown when | Metrics |
|---|---|---|
| **Site Usage** | Always | Sessions, Engagement Rate, Pages Per Session, Average Engagement Time Per Session, Total Users |
| **Goals** | The Property has an active goal event definition | Sessions, Goal Events, Goal Value, Goal Events Per Session |
| **Ecommerce** | `enableEcommerceReporting` is on for the Property | Sessions, Transactions, Revenue, Revenue Per Session, Average Order Value, Ecommerce Conversion Rate |

<!-- END GENERATED: report-metric-sets -->

Their keys are `site_usage`, `goals` and `ecommerce`. `metricSets` narrows or reorders them, or replaces them:

| Form | |
|---|---|
| A list of keys, `[ "ecommerce", "site_usage" ]` | Those of the Property's sets, in this order. A key the Property does not offer is skipped |
| An object, `{ "roi": { "label": "ROI", "metrics": "transactionRevenue,sessions", "chartMetric": "transactionRevenue" } }` | This report's own sets. Each needs `label` and `metrics`; `chartMetric` is optional |

`metrics` and `metricSets` cannot both be declared. A widget's `metricSets`, a list of set keys, draws it only on those tabs.

## Metrics: a widget's query replaces

A widget measures the report's `metrics`, or the current metric set's, unless its `query` names `metrics`, which replace them. The rule for both: **a key inside `query` replaces that query parameter; a key on the widget itself (`constraints`) adds to the report's.**

## Widgets

Each widget draws one thing. The keys every type takes:

| Key | |
|---|---|
| `type` | **Required.** See the types below |
| `id` | The widget's name in the page; also its `data-ui="widget:<id>"` hook. Letters, digits and `_` are kept, anything else becomes `_` |
| `container` | The element id the widget draws into. Defaults to `id` |
| `query` | The widget's result set request: `metrics`, `dimensions`, `sort`, `resultsPerPage` and any other parameter on [[Reporting API\|v2-Reporting-API]]. Merged over the report's metrics and constraints |
| `constraints` | Added to the report's. See [Constraints](#constraints) |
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
| `widget <n> puts "constraints" inside "query", …` | |
| `constraint <n> needs a "dimension"` | For the report's constraints or, prefixed `widget <n>: `, a widget's |
| `constraint on "<dimension>" needs either a "value" or a "fromParam"` | |
| `constraint on "<dimension>" is "empty", which takes no value` | |
| `constraint on "<dimension>" reads the undeclared parameter "<name>"` | |
| `report link <n> needs a "reportId"` (or `"label"`), and `params` that are not a flat map of scalars | |
| `a report-links widget with no links renders an empty list` | |
| `"deprecated" must be an object with a "message"`, `a deprecation notice needs a "message" saying what changed` | |
| `"metricSets" must be a non-empty list …`, `metric set "<key>" needs a "label" and "metrics"; …` | |
| `"metrics" and "metricSets" cannot both be declared: …` | |

A definition is not checked for metric and dimension names when it is opened; an unknown name fails the widget's query instead, with `"<name>" cannot be queried here.` A custom report is checked for them when it is saved: see [Custom reports](#custom-reports).

## Custom reports

A [[custom report|v2-Custom-Reports]] built in the report editor is stored in this format, as JSON, in the `definition` column of `owa_custom_report`. Its `title` is the report's name. A funnel is a row of the same table whose definition is its steps. There is no REST route for custom reports; each widget's data is an ordinary result set from `GET base/v1/reports` (see [[Reporting API|v2-Reporting-API]]).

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
| Each widget's rules | See [[Report Widgets\|v2-Report-Widgets#what-a-widget-must-satisfy]] |
| Every metric and dimension resolves for the report's Property, its [[custom dimensions\|v2-Custom-Dimensions]] included | `Widget 2 names "…", which is not a known dimension.` |
| Its `settings` hold only `constraints`, the filter every widget applies, by dimensions that resolve and reading no URL value | `A saved report's settings take only constraints; this one has …` |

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
