> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Reports|Reports]].

The reports OWA ships, in the order the report navigation shows them. Most are defined as JSON (see [[Report Definitions]]); two are rendered by their own controller.

A report needs a Profile selected, and shows nothing until the Property's reporting cube exists. See [[Reporting Cubes|v2-Reporting-Cubes]].

> The tables below are generated from the code. To change one, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: reports -->

### Dashboard

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Dashboard | `dashboard` | The site's users, page views and engagement, with its top events, pages, channels, sources and visits. | `eventName`, `pagePath`, `newVsReturning`, `attributedChannel`, `sessionSource`, `ipAddress`, `hostName`, `landingPage`, `sessionSourceMedium`, `city`, `country`, `priorSessionCount` | `sessions`, `totalUsers`, `pageViews`, `pageViewsPerSession`, `engagementRate`, `averageEngagementTimePerSession`, `eventCount` | — |

### Realtime

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Realtime | `realtime` | Activity on the site in the last thirty minutes, read from incoming events as they arrive and refreshed while the page is open. | Rendered by `base.reportRealtime` | — | — |

### Traffic

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Traffic | `traffic` | Where sessions came from: channels, sources, campaigns, countries and landing pages. | `landingPageTitle`, `attributedChannel`, `attributedSource`, `attributedCampaign`, `sessionSource`, `country`, `attributedSourceMedium` | `sessions`, `totalUsers` | — |
| Channels | `channels` | Sessions by the channel of their attributed source: Direct, Organic Search, Referral, Paid Search and the rest. | `attributedChannel` | The site's metric sets | — |
| Search Terms | `keywords` | Sessions from organic search by the search terms that brought them. | `sessionSearchTerms` | The site's metric sets | `sessionChannel==Organic Search` |
| User Acquisition | `user-acquisition` | New and total users by the channel and source / medium that first acquired them. | `firstChannel`, `firstSourceMedium` | `newUsers`, `totalUsers`, `sessions` | — |
| Search Engines | `search-engines` | Sessions from organic search, by search engine. | `sessionSource` | The site's metric sets | `sessionChannel==Organic Search` |
| Referring Web Sites | `referring-sites` | Sessions referred by other web sites, by referring host. | `sessionSource` | The site's metric sets | `sessionMedium==referral` |
| Campaigns | `campaigns` | Sessions by attributed campaign, for sessions credited to a campaign. | `attributedCampaign` | The site's metric sets | `attributedCampaign!=(not set)` |
| Ad Performance | `ads` | Sessions by the ad of their attributed source, for sessions credited to an ad. | `attributedAd` | The site's metric sets | `attributedAd!=(not set)` |
| Model Comparison | `model-comparison` | Conversions, transactions and revenue credited to the channel that first acquired the user, beside the channel credited by the last touch in the attribution window. | `firstChannel`, `attributedChannel` | `goalConversions`, `transactions`, `transactionRevenue` | — |
| Creative Performance | `creative-performance` | Sessions by attributed ad and the landing page it led to. | `attributedAd`, `landingPage` | The site's metric sets | — |

### Visitors

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Visitors | `visitors` | Users, new users and sessions, by browser, host and number of prior sessions. | `browserType`, `hostName`, `priorSessionCount` | `totalUsers`, `newUsers`, `sessions` | — |
| Geo-location | `geolocation` | Sessions by the visitor's country. | `country`, `countryCode` | The site's metric sets | — |
| Domains | `hosts` | Sessions by the host the pages were served from. | `hostName` | The site's metric sets | — |
| Visitor Loyalty | `visitors-loyalty` | Sessions by how many sessions the visitor had before. | `priorSessionCount` | The site's metric sets | — |
| Browser Types | `browsers` | Sessions by browser, without its version. | `browserType` | The site's metric sets | — |
| Operating Systems | `os` | Sessions by operating system, without its version. | `osType` | The site's metric sets | — |
| Latest Visits | `latest-visits` | Visits by the visitor's address, landing page, source / medium, location and number of prior sessions. | `ipAddress`, `landingPageLocation`, `sessionSourceMedium`, `city`, `country`, `priorSessionCount` | `sessions`, `pageViewsPerSession` | — |

### Content

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Content | `content` | What was viewed: top pages, page titles, content groups, landing pages and clicked elements. | `pageTitle`, `contentGroup`, `landingPage`, `pagePath`, `domElementId` | `sessions`, `pageViews`, `pageViewsPerSession`, `exits`, `eventCount` | — |
| Pages | `pages` | Page views and sessions by page path, query string, title and content group. | `pagePath`, `pageQuery`, `pageTitle`, `contentGroup` | `pageViews`, `sessions` | — |
| Page Types | `page-types` | Sessions and page views by content group. | `contentGroup` | `sessions`, `pageViews` | — |
| Entry Pages | `entry-pages` | Sessions by landing page, with bounce and engagement rates. | `landingPage`, `landingPageTitle` | `sessions`, `bounceRate`, `engagementRate` | — |
| Exit Pages | `exit-pages` | The pages sessions ended on, with exits and exit rate. | `pagePath`, `pageTitle` | `pageViews`, `exits`, `exitRate` | — |
| Clicks | `clicks` | Click events by page and by the id of the element clicked. | `pagePath`, `domElementId` | `eventCount` | `eventName==click` |
| Scroll Depth | `scroll-depth` | How far down page views were scrolled, site-wide and by page: each page view that scrolled counts once, at the deepest threshold it reached, with the users who scrolled. | `scrollDepth`, `pagePath` | `eventCount`, `scrolledUsers` | `eventName==scroll` |
| Site Search | `site-search` | What visitors searched this site for, as searches and as the sessions that searched. | `searchTerm` | `eventCount`, `sessions` | `eventName==view_search_results` |
| Recordings | `domstreams` | Session recordings, one row per recording and newest first, with its length and its counts of clicks and key presses. | Rendered by `domstream.reportDomstreams` | — | — |
| Forms | `forms` | Forms started and submitted, site-wide and by the page the form was on, with the share of starts that were submitted. | `pagePath` | `formStarts`, `formSubmits`, `formSubmitRate` | `eventName=~^form_(start\|submit)$` |

### Ecommerce

Requires the `view_reports_ecommerce` capability.

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Ecommerce | `ecommerce` | Transactions, revenue and e-commerce conversion rate, by attributed source. | `attributedSource` | `sessions`, `transactions`, `transactionRevenue`, `ecommerceConversionRate`, `revenuePerSession`, `revenuePerTransaction` | — |
| Revenue | `revenue` | Transaction revenue by day. | date | `transactionRevenue` | — |
| Transactions | `transactions` | Each transaction by order id, with its revenue, tax, shipping and refunds. | `transactionId` | `sessions`, `transactions`, `transactionRevenue`, `taxRevenue`, `shippingRevenue`, `refunds`, `refundAmount`, `netRevenue`, `revenuePerSession`, `revenuePerTransaction`, `ecommerceConversionRate` | — |
| Average Order Value | `avg-order-value` | Average revenue per transaction, by day. | date | `revenuePerTransaction` | — |
| Conversion Rate | `ecommerce-conversion-rate` | The share of sessions with a transaction, by day. | date | `sessions`, `ecommerceConversionRate` | — |

### Goals

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Goals | `goals` | Goal conversions and the goal conversion rate per session, by day. | date | `sessions`, `goalConversions`, `goalConversionRatePerSession` | — |

### Reached from other reports

These reports have no navigation entry. They open from a row or link in another report.

| Report | Id | What it shows | Groups by | Metrics | Constrained to | Linked from |
|---|---|---|---|---|---|---|
| Page Detail | `document` | Page views and sessions for one page over the period, with links to its heatmap and its element clicks. | date | `sessions`, `pageViews` | the `pagePath` URL parameter | `dashboard`, `entry-pages`, `exit-pages`, `pages` |
| Dom Clicks | `dom-clicks` | Clicks on one page, by the id and tag of the element clicked. | `domElementId`, `domElementTag` | `eventCount` | `pagePath==` the `pagePath` URL parameter; `eventName==click` | `document` |
| Events | `events` | Every event recorded on the site by name, with its count and the sessions and users that raised it. | `eventName` | `eventCount`, `sessions`, `totalUsers` | — | `dashboard` |
| Sources | `sources` | Sessions by attributed source and medium. | `attributedSourceMedium` | The site's metric sets | — | `ecommerce`, `traffic` |

<!-- END GENERATED: reports -->
