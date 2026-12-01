> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Data Access API|Data-Access-API]].

A **result set** is one or more metrics, optionally broken down by dimensions, over a date range, read from a Property's [[reporting cube|v2-Reporting-Cubes]]. Every report widget fetches its data as a result set. Outside the screens, ask for one through the [[REST API|v2-REST-API]] or from PHP.

## From the REST API

`POST base/v2/reports`, with the [parameters](#request-parameters) as a JSON object:

```bash
curl -X POST -H "Authorization: Bearer <password>" \
  -H "Content-Type: application/json" \
  -d '{
        "propertyId": "3",
        "metrics": [ "sessions", "pageViews" ],
        "dimensions": [ "pagePath" ],
        "period": "last_seven_days",
        "dimensionFilters": [ { "dimension": "deviceType", "value": "mobile" } ],
        "metricFilters": [ { "metric": "pageViews", "operator": ">=", "value": 10 } ],
        "sort": [ { "name": "pageViews", "descending": true } ],
        "resultsPerPage": 10
      }' \
  "https://owa.example.com/api/base/v2/reports"
```

The request needs the `view_reports` capability on a Profile of the Property. Authentication, the response envelope and the status codes are on [[REST API|v2-REST-API]].

## From PHP

Inside a booted OWA, build the query with `\OWA\Module\Base\Classes\ResultSetManager`:

```php
require_once '/path/to/owa/owa.php';

$owa = new owa();

$rsm = new \OWA\Module\Base\Classes\ResultSetManager;

$rsm->setMetrics( [ 'sessions', 'pageViews' ] );
$rsm->setDimensions( [ 'pagePath' ] );
$rsm->setPropertyId( '3' );
$rsm->setTimePeriod( 'last_seven_days' );
$rsm->setFilters(
    [ [ 'dimension' => 'deviceType', 'value' => 'mobile' ] ],
    [ [ 'metric' => 'pageViews', 'operator' => '>=', 'value' => 10 ] ]
);
$rsm->setSort( [ [ 'name' => 'pageViews', 'descending' => true ] ] );
$rsm->setLimit( 10 );

$rs = $rsm->getResults();

foreach ( $rs->getResultsRows() as $row ) {

    echo $row['pagePath']['value'], ' ', $row['pageViews']['formatted_value'], "\n";
}
```

| Call | REST parameter |
|---|---|
| `setMetrics( [ … ] )` | `metrics` |
| `setDimensions( [ … ] )` | `dimensions` |
| `setPropertyId( … )` | `propertyId` |
| `setSiteId( … )` | `siteId` |
| `setTimePeriod( $period, $startDate, $endDate )` | `period`, `startDate`, `endDate`. For a range, pass `'date_range'` and both dates |
| `setFilters( $dimensionFilters, $metricFilters )` | `dimensionFilters` and `metricFilters` |
| `setSegment( [ … ] )` | `segment` |
| `setSort( [ … ] )` | `sort` |
| `setLimit( … )`, `setPage( … )` | `resultsPerPage`, `page` |

Each setter takes its part as the REST parameter does, and checks it the same way: a part of the wrong form, or a name that is not a metric or a dimension, is a request error, and the query is not run. PHP calls are not checked against any user's capabilities, and the period is not validated. `getResults()` returns the result set object described [below](#the-result-set).

## Request parameters

| Parameter | Default | |
|---|---|---|
| `metrics` | — | **Required.** A list of metric names |
| `dimensions` | None: the totals alone | A list of dimension names |
| `propertyId` | See [Which Property](#which-property) | The Property whose cube is read |
| `siteId` | — | A Profile's tracking id: only that Profile's events are counted |
| `period` | `today` | A predefined period, or `date_range` |
| `startDate`, `endDate` | — | `YYYYMMDD`, both or neither |
| `startTime`, `endTime` | — | [Unix seconds](#dates-and-periods), both or neither |
| `compare` | — | A [comparison period](#comparing-two-periods) |
| `compareStartDate`, `compareEndDate` | — | The comparison's dates, `YYYYMMDD` |
| `dimensionFilters` | — | [Filters](#filters) on dimensions: a list of `{ "dimension", "operator", "value" }` |
| `metricFilters` | — | [Filters](#filters) on metrics: a list of `{ "metric", "operator", "value" }` |
| `segment` | — | See [Segments](#segments) |
| `sort` | Unsorted | A list of `{ "name", "descending" }`; see [Sort](#sort) |
| `resultsPerPage` | 25, or every interval of the period when grouped by date | Rows per page, 1 to 1,000 |
| `page` | 1 | The page of rows |
| `rowValues` | — | An object of a dimension name to a list of up to 25 of its values: only those rows are returned. The dimension must be one of `dimensions`, and not `date`, `dateHour`, `yearMonth` or `year` |

`metrics`, `dimensions`, `sort`, `segment`, `dimensionFilters` and `metricFilters` are JSON lists, in the request's body; no URL carries a query. Any other parameter is refused with a 400 naming it. The REST route's own table, with each parameter's form, is on [[REST API|v2-REST-API#post-basev2reports]]. Names are those in [[Metrics and Dimensions|v2-Metrics-and-Dimensions]]. Over REST, a request may name any number of metrics and dimensions; a custom report widget is held to the limits on [[Report Definitions|v2-Report-Definitions#what-a-widget-must-satisfy]].

## Which Property

A result set reads one Property's cube, which holds every Profile of the Property.

| The request names | Reads | Counts |
|---|---|---|
| `propertyId` | That Property | Every Profile of it |
| `siteId` | That Profile's Property | That Profile only |
| Both | `propertyId`'s Property | Only `siteId`'s events |
| Neither | Over REST, nothing: refused with a 422, `Name the Property with propertyId, or a Profile with siteId.`, whoever asks | — |

The REST API never infers the Property, and never reads or writes the last-Property cookie (`lpr`) the report screens use. Capabilities are checked against the Property: access to any Profile of it is access to the Property. A `siteId` parameter replaces a `siteId` filter in `dimensionFilters`.

A Property's [[custom dimensions|v2-Custom-Dimensions]] can be named once it is known, from `propertyId` or `siteId`, as `cd_<name>`, such as `cd_plan`.

Until the Property's first cube build, the request answers **409**, with the reason in `data.notReady`: `state` (`scheduler` when the scheduled jobs are not running, `waiting` when the first build has not run, `no_property`), `headline`, `message`, `cron` and `property_id`.

## Dates and periods

`period` is one of these, or `date_range`:

<!-- BEGIN GENERATED: report-periods -->

| Predefined period | `owa_period` | Covers |
|---|---|---|
| Today | `today` | Today |
| Yesterday | `yesterday` | Yesterday |
| This week (Sun – Sat) | `this_week` | Sunday to Saturday of the current week |
| Last 7 days | `last_seven_days` | Today and the six days before it |
| Last week (Sun – Sat) | `last_week` | Sunday to Saturday of the previous week |
| Last 28 days | `last_28_days` | Today and the 27 days before it |
| Last 30 days | `last_thirty_days` | Today and the 29 days before it |
| This month | `this_month` | The current calendar month |
| Last month | `last_month` | The previous calendar month |
| Last 90 days | `last_90_days` | Today and the 89 days before it |
| This quarter | `quarter_to_date` | The current calendar quarter |
| This year | `this_year` | The current calendar year |
| Last calendar year | `last_year` | The previous calendar year |

<!-- END GENERATED: report-periods -->

| The request gives | The range |
|---|---|
| Nothing | `today` |
| `period` | That period |
| `startDate` and `endDate` | That range, as `date_range`, whatever `period` says |
| `startTime` and `endTime`, without both dates | Events whose time is from `startTime` to the end of the second `endTime`, whatever `period` says |
| One date and a predefined `period` | The period. The date is ignored |
| One date and no `period`, or `period=date_range` without both dates | Refused |

Days are calendar days in the install's `timezone`. Over REST, a date that is not one is refused with a 400, `startDate=<value>: Not a date. Dates are yyyymmdd.`, and so is a range that starts after it ends, `endDate=<value>: The start date (…) is after the end date (…).` A period not on the list is refused with a 400, `period=<value>: "<value>" is not an allowed value. Allowed: …`. One date alone, or `date_range` without both dates, is refused with a 422.

### Comparing two periods

`compare` puts a second period's numbers beside the first's:

| `compare` | The comparison |
|---|---|
| `previous_period` | The same number of days, just before. A range of whole calendar months steps back whole months |
| `previous_period_dow` | Moved back by the length rounded up to whole weeks, so weekdays line up |
| `previous_year` | The same dates a year earlier; 29 February becomes the 28th |
| `previous_year_dow` | 364 days earlier, the same weekdays |
| `date_range` | `compareStartDate` to `compareEndDate`. Those two dates without `compare` mean the same |

A "this week", "this month" or similar period is compared over the whole of it, not only the days so far.

The result set then carries `compare` (`compare`, `startDate`, `endDate` and the comparison's `aggregates`), and every metric cell gains `compare_value`, `compare_formatted_value` and `change`, which is `(value − compare_value) / compare_value`, or `null` when either is missing or the comparison is zero. Rows are matched on their dimension values; `date`, `dateHour`, `yearMonth` and `year` are matched by position in the period instead. A grouped result set also lists, after its own rows, the groups only the comparison has.

## Filters

A filter is a name, an operator and a value. `dimensionFilters` and `metricFilters` are each a list of filters; a row must match all of them.

```json
"dimensionFilters": [
    { "dimension": "pagePath", "operator": "=@", "value": "/blog" },
    { "dimension": "source", "operator": "notEmpty" }
],
"metricFilters": [
    { "metric": "pageViews", "operator": ">", "value": 100 }
]
```

`operator` is `==` when left out. The operators:

<!-- BEGIN GENERATED: filter-operators -->

| Operator | Meaning |
|---|---|
| `==` | is |
| `!=` | is not |
| `>=` | is at least |
| `<=` | is at most |
| `>` | is greater than |
| `<` | is less than |
| `=~` | matches the regular expression |
| `!~` | does not match the regular expression |
| `=@` | contains |
| `!@` | does not contain |
| `empty` | has no value, and is written without a `value`; `==` with the value `(not set)` is the same test. |
| `notEmpty` | has a value, and is written without a `value`; `!=` with the value `(not set)` is the same test. |

<!-- END GENERATED: filter-operators -->

In `dimensionFilters`, `empty` and `notEmpty` are written as the operator, with no value.

| Rule | |
|---|---|
| A dimension filter | Filters the events counted, before the metrics are counted |
| A metric filter | Filters the rows, by the metric's counted value for each row. The totals in `aggregates` are of the rows kept |
| A metric filter on a calculated metric, such as a ratio | Refused: `"<name>" is calculated from other metrics, so it cannot be filtered on.` |
| The same name twice | Both apply: `pagePath` `=@` `/blog` and `pagePath` `!@` `/blog/tag` is the blog without its tag pages |
| A metric in `dimensionFilters` | Refused: `<name> is a metric: filter it in metricFilters.` |
| A name in `metricFilters` that is not a metric | Refused: `<name> is not a metric.` |
| A name in `dimensionFilters` that is not a dimension | Refused, and the query is not run |
| A filter with no value | Refused: `The filter on <name> has no value.` |
| `empty`, `notEmpty` | Only a dimension can be tested for them. In `metricFilters` they are refused. On a number dimension `empty` is a missing number, not 0 |
| `empty` or `notEmpty` on a Yes/No dimension | Refused: `<label> is Yes or No, so it cannot be (not set). Filter on Yes or No.` |
| `(unknown)` | The values OWA could not work out; in a joined dimension, one part of the value: `firstSourceMedium` `==` `(unknown) / referral` |
| A channel, or `New` or `Returning` | Taken in English or in the words the locale shows |
| A `yyyymmdd` date on `sessionStartTime` | Compares whole days in the installation's timezone |

`=~` and `!~` run in the database, and a [[pattern that could run for too long|v2-Metrics-and-Dimensions#regular-expressions]] is refused. A query that runs for more than 60 seconds is stopped.

## Segments

`segment` is a list of [dimension filters](#filters), such as `[ { "dimension": "deviceType", "value": "mobile" } ]`. Only the cube rows that match it, within the period and the `siteId`, are read; the request's own filters apply on top. A name in it that is not a dimension or a metric is refused, and so is a metric: `"<name>" is a metric; a segment can select only on dimensions.` A segment of text, such as 1.x's `dynamic::` and `id::` segments, is refused.

## Sort

`sort` lists names from the request's `metrics` and `dimensions`, in order of precedence, each with `descending` `true` or `false` (`false` when left out):

```json
"sort": [ { "name": "date", "descending": true }, { "name": "sessions" } ]
```

A name not among the request's metrics or dimensions is ignored.

## Pages

| | |
|---|---|
| Rows per page | `resultsPerPage`: 25 when not given; at most 1,000. A result set grouped by `date`, `dateHour`, `yearMonth` or `year` without `resultsPerPage` returns every interval of the period |
| Page | `page`, from 1 |
| Which rows | Page N is rows (N − 1) × `resultsPerPage` + 1 to N × `resultsPerPage` |
| What is counted | `more` is `true` when a row exists past this page. `totalRows` counts the result's rows up to ten pages past this one; `totalCapped` is `true` when the count stopped there, and `totalRows` is then a lower bound. The pages are `totalRows` over `resultsPerPage`, rounded up |
| The next page | `query` is the request as it was read, with `page` and `resultsPerPage`. Post it again with `page` one higher |

## The result set

`data` on the REST API, or the object `getResults()` returns:

<!-- BEGIN GENERATED: result-set-fields -->

| Field | Type | |
|---|---|---|
| `page` | integer | This page, from 1: rows (page - 1) * resultsPerPage + 1 to page * resultsPerPage. |
| `resultsPerPage` | integer or null | Rows a page. null when the result set is not paged. |
| `more` | boolean or null | true when a row exists past this page. |
| `totalRows` | integer or null | The rows of the result, counted up to ten pages past this one. null when the result set is not paged. |
| `totalCapped` | boolean | true when the count stopped ten pages past this one, and totalRows is a lower bound. |
| `aggregates` | object | The totals over every row: metric name => cell. |
| `resultsRows` | list | The rows of this page, each name => cell. Empty without dimensions. |
| `query` | object or null | The request as it was taken, the defaults filled: its parameters, with page and resultsPerPage. Post it again with another page for that page. |
| `timePeriod` | object or null | period, startDate, endDate, startTime, endTime, label, currentHour, axisEndDate. |
| `labels` | object or null | Name => label for each metric and dimension of the query, rows or none. |
| `compare` | object or null | The comparison, when compare was asked for: compare, startDate, endDate and its aggregates. |
| `asOf` | integer or null | When the cube rows read were built, Unix time. null with no rows. |
| `currencyExponent` | integer | How many digits of a currency value are below the major unit, for the Property's currency. |
| `relatedDimensions` | object | The dimensions that could be added to this query, by group. |
| `relatedMetrics` | object | The metrics that could be added to this query, by group. |
| `notReady` | object or null | Why the Property has no cube yet. null otherwise. |
| `unavailable` | string or null | Why the database could not answer. null otherwise. |
| `errors` | list or null | Messages about the query, the request errors among them. |
| `request_errors` | list | The messages that refused the query: it was not run. |
| `guid` | string or null | A hash of the result set, which changes when its content does. |

<!-- END GENERATED: result-set-fields -->

The response holds these fields and no others.

A cell:

```json
{
    "result_type": "metric",
    "name": "pageViews",
    "value": 1234,
    "formatted_value": "1,234",
    "label": "Page Views",
    "data_type": "integer"
}
```

`result_type` is `metric` or `dimension`. A dimension whose value is empty has `formatted_value` "(not set)"; one OWA could not resolve has "(unknown)". A channel and New or Returning are translated in `formatted_value`; `value` is the stored English. A `decimal` metric's `formatted_value` has the metric's decimal places, in the locale's number format.

## Errors

| | Over REST |
|---|---|
| A missing `metrics`; a parameter the route does not take; a period, `compare`, date, number or filter of a form its parameter does not take; a range that starts after it ends | 400, with each parameter's message in `error` |
| One date alone, or `date_range` or `compare=date_range` without both dates | 422, with the message in `error` |
| An unknown metric or dimension (`"<name>" cannot be queried here.`), a refused filter or segment, a bad `rowValues` | 422. The query is not run; `error` holds the messages, and `data.request_errors` lists them |
| Neither `propertyId` nor `siteId` | 422, with the message in `error` |
| `errors`: messages that did not stop the query | Returned with the result set, 200 |
| The Property has no cube yet | 409, `Reporting for this Property is not ready yet.`, with `data.notReady` |
| The database refused one of the request's statements, the comparison's included, or stopped one at the time limit | 503, with no rows: `The database could not answer this report. Try again in a moment.`, in `error` and `data.unavailable` |

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| `limit` | Refused. Use `resultsPerPage` |
| `offset` | Refused. Use `page` |
| `format` | Refused. The response is JSON |
| `GET base/v1/reports` with `constraints` text | `POST base/v2/reports` with `dimensionFilters` and `metricFilters` |
| `self`, `next`, `previous` links | `query`: post it again with the next `page` |
| `segment=id::<n>`, `segment=dynamic::…` | Refused. A segment is a list of dimension filters |
| `metrics`, `dimensions` and `sort` as comma-separated text | Lists |
| `apiKey`, `signature` | Refused. Use [[application passwords\|v2-Application-Passwords]] |
| 1.x metric and dimension names | 2.0's names, on [[Metrics and Dimensions\|v2-Metrics-and-Dimensions]] |

See also [[REST API|v2-REST-API]] · [[Metrics and Dimensions|v2-Metrics-and-Dimensions]] · [[Reports|v2-Reports]]
