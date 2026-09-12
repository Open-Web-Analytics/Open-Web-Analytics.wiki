Most of what OWA shows you is a **report**: one thing measured, broken down by
another, drawn as a chart or a table. This page lists the reports OWA ships. You
can also [[build your own|Custom-Reports]].

## Opening a report

Every report is reached through one action and its **report id**:

```
http://yourdomain/path/to/owa/index.php?do=base.report&reportId=pages&siteId=<your site id>
```

`reportId` is the id in the table below. `siteId` is the Tracking ID on the
Observation Profile's own screen.

> **Changed in 1.13.0.** Reports used to have an action each —
> `do=base.reportPages`. Those URLs answer 404 now. See [[Updating]].

Add `period=` to open it on a range other than the default — `today`,
`last_seven_days`, `last_thirty_days`, or `startDate=` and `endDate=`.

## The reports

Reports whose title ends in `…` are **detail** reports: they describe one value
of a dimension, and are normally reached by clicking a row in the report above
them rather than by URL.

| Report id | Title | Grouped by | Widgets |
|---|---|---|---|
| `action-detail` | Action Detail | `date`, `actionLabel` | trend, grid |
| `action-group` | Action Group | `date`, `actionGroup`, `actionName` | trend, grid |
| `action-groups` | Action Groups | `date`, `actionGroup` | trend, grid |
| `action-tracking` | Actions | `date`, `actionName`, `actionGroup` | trend-card, grid-card |
| `ad-detail` | Ad | `date` | trend |
| `ad-type-detail` | Ad Type | `date` | trend |
| `ad-types` | Ad Types | `date`, `adType` | trend, grid |
| `ads` | Ad Performance | `date`, `ad` | trend, grid |
| `anchortext` | Referral Link Text | `date`, `referralLinkText` | trend, grid |
| `attribution-history` | Attribution History | `date`, `latestAttributions` | trend, grid |
| `avg-order-value` | Average Order Value | `date` | trend, grid |
| `browsers` | Browser Types | `date`, `browserType` | trend, grid |
| `campaign-detail` | Campaign | `date` | trend |
| `campaigns` | Campaigns | `date`, `campaign` | trend, grid |
| `clicks` | Clicks | `date`, `pagePath`, `domElementId` | trend, grid |
| `content` | Content Overview | `date`, `pageTitle`, `pageType`, `entryPagePath`, `exitPagePath`, `domElementId` | trend-card, grid-card, report-links |
| `creative-performance` | Creative Performance | `date`, `ad`, `entryPagePath` | trend, grid |
| `dashboard` | Dashboard | `date`, `pagePath`, `isRepeatVisitor`, `medium`, `actionGroup`, `actionName`, `referralWebSite`, `ipAddress`, `hostName`, `entryPagePath`, `source`, `city`, `country`, `priorVisitCount` | trend-card, grid-card, pie, grid |
| `days-to-purchase` | Days To Purchase | `date`, `daysToTransaction` | trend, grid |
| `document` | Page Detail | `date`, `priorPagePath`, `priorPageTitle`, `pagePath`, `pageTitle` | trend, grid, heatmap-link, report-links |
| `dom-clicks` | Dom Clicks | `date`, `domElementId`, `domElementName`, `domElementTag`, `domElementClass` | trend, grid |
| `ecommerce-conversion-rate` | Conversion Rate | `date` | trend, grid |
| `ecommerce` | Ecommerce | `date`, `productName`, `source` | trend, grid-card, grid |
| `entry-pages` | Entry Pages | `date`, `entryPagePath`, `entryPageTitle` | trend, grid |
| `exit-pages` | Exit Pages | `date`, `exitPagePath`, `exitPageTitle` | trend, grid |
| `feeds` | Feeds | `date`, `feedType` | trend, grid |
| `geolocation` | Visitor Geolocation | `date`, `country`, `countryCode` | trend, grid |
| `goals` | Goals | `date` | trend, metric-boxes |
| `hosts` | Host Names | `date`, `hostName` | trend, grid |
| `keywords` | Referring Search Terms | `date`, `referralSearchTerms` | trend, grid |
| `latest-visits` | Latest Visits | `ipAddress`, `entryPageUrl`, `medium`, `source`, `city`, `country`, `priorVisitCount` | grid |
| `os` | Operating Systems | `date`, `osType` | trend, grid |
| `page-types` | Page Types | `date`, `pageType` | trend, grid |
| `pages` | Pages | `date`, `pagePath`, `pageTitle`, `pageType` | trend, grid |
| `product-categories` | Product Categories | `date`, `productCategory` | trend, grid |
| `product-category-detail` | Product Category | `date` | trend |
| `product-detail` | Product Detail | `date` | trend |
| `product-sku-detail` | Product SKU | `date` | trend |
| `product-skus` | Product SKUs | `date`, `productSku` | trend, grid |
| `products` | Products | `date`, `productName` | trend, grid |
| `referring-sites` | Referring Web Sites | `date`, `referralWebSite` | trend, grid |
| `revenue` | Total Revenue | `date` | trend, grid |
| `search-engines` | Search Engines | `date`, `referralWebSite` | trend, grid |
| `source-detail` | Source Detail | `date` | trend |
| `sources` | Sources | `date`, `source`, `medium` | trend, grid |
| `traffic` | Traffic Sources | `date`, `entryPageTitle`, `medium`, `source`, `campaign`, `referralWebSite`, `country` | trend-card, grid-card, pie, grid |
| `transactions` | Transactions Overview | `date`, `timestamp`, `transactionId` | trend, grid |
| `visitors-age` | Visitor Age | `date`, `daysSinceFirstVisit` | trend, grid |
| `visitors-loyalty` | Visitor Loyalty | `date`, `priorVisitCount` | trend, grid |
| `visitors-recency` | Visitor Recency | `date`, `daysSinceLastVisit` | trend, grid |
| `visitors` | Visitors | `date`, `browserType`, `hostName`, `priorVisitCount`, `daysSinceLastVisit`, `daysSinceFirstVisit` | trend-card, grid-card |
| `visits-to-purchase` | Visits To Purchase | `date`, `visitsToTransaction` | trend, grid |

## Where these come from

Each row is a JSON file in `modules/Base/reports/`, and a module may ship its
own. The format is documented in [[Report Definitions|Report-Definitions]] —
that page is for authoring a definition in a module; [[Custom Reports|Custom-Reports]]
is for building one through the interface.

## See also

[[Custom Reports|Custom-Reports]] · [[Report Widgets|Report-Widgets]] ·
[[Report Definitions|Report-Definitions]] · [[Metrics & Dimensions|Metrics-&-Dimensions]] ·
[[REST API|REST-API]]
