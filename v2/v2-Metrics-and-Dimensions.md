> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Metrics & Dimensions|Metrics-&-Dimensions]].

A **metric** is a number a report measures, such as Sessions or Bounce Rate. A **dimension** is a value a report groups or filters by, such as Page Path or Channel.

Every 2.0 metric and dimension reads the Property's reporting cube (see [[Data Model|v2-Data-Model]]). Any metric can be broken down by any dimension. Custom dimensions are registered per Property and are not listed here. See [[Custom Dimensions|v2-Custom-Dimensions]].

## Where you use them

| Where | What you give |
|---|---|
| A report's table | Choose a dimension's **Label** from the heading's picker, or filter on a metric or dimension. See [[Reports\|v2-Reports]]. |
| A custom report widget | Choose by **Label** in **Widget settings**. See [[Reports\|v2-Reports]]. |
| A report definition or a REST API request | Give the **Name**: `metrics=sessions,bounceRate`, `dimensions=pagePath`, `sort=sessions-` (a trailing `-` sorts descending). |

## Filtering by a dimension or a metric

A filter, or **constraint**, is written `name` + operator + value. Separate several with commas; a row must match all of them.

<!-- BEGIN GENERATED: constraint-operators -->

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
| `==(not set)` | is empty. A report definition's array form writes it as the operator `empty`. |
| `!=(not set)` | is not empty. A report definition's array form writes it as the operator `notEmpty`. |

<!-- END GENERATED: constraint-operators -->

For example: `sessionChannel==Organic Search`, `deviceType!=desktop`, `pageViews>10`, `pagePath=~^/blog/`, `pageTitle=@pricing`.

`(not set)` stands for an empty value: `attributedCampaign==(not set)` is "is not set" and `attributedCampaign!=(not set)` is "has a value". On a number dimension, such as `priorSessionCount` or `hour`, it is a missing number: `priorSessionCount==(not set)` does not select 0. Only a dimension can be tested for `(not set)`; on a metric it is refused, and so is on a Yes/No dimension such as `isOutbound`, which is filtered on `Yes` or `No`. A metric calculated from others, such as a ratio, cannot be constrained on. A comma in a value is written `%2C` and a `%` as `%25`; any other `%` is read as itself.

`(unknown)` selects the values OWA could not work out: `firstSource==(unknown)`. In a dimension joined from several, it stands for one part: `firstSourceMedium==(unknown) / referral`.

The channel dimensions (`sessionChannel`, `attributedChannel`, `firstChannel`) and `newVsReturning` are shown in the reader's language, and a filter on them takes either the English or the translated word.

On `sessionStartTime`, a date written `yyyymmdd` compares whole days in the installation's timezone: `sessionStartTime<20261101` is the sessions that started before 1 November, and `sessionStartTime==20261101` those that started on it. A value in epoch seconds is compared as given.

### Regular expressions

`=~` and `!~` run the pattern in the database, against every row in the period. A filter with one of these patterns is refused with an error, and the query is not run:

<!-- BEGIN GENERATED: regex-limits -->

| A pattern is refused when it is |
|---|
| Longer than 256 characters |
| Not a valid regular expression |
| A backreference, such as `\1` |
| A repeated group that itself contains a repeat, such as `(a+)+` or `(\w*)*` |
| A repeat of more than 100, such as `{101}` |
| Written with syntax MySQL does not run: `[[:<:]]` or `[[:>:]]` (use `\b`), a branch reset `(?\|`, `\K`, recursion such as `(?R)`, `(?1)` or `(?&name)`, a conditional `(?(`, a verb such as `(*FAIL)`, `(?P` or `(?'name'` groups, `\g` or `\k` references, `\C`, `\N`, `\o`, inline flags other than `i`, `m`, `s` and `x`, or an unescaped `[` or `&&` inside a character class |

A report query that runs for more than 60 seconds is stopped.

<!-- END GENERATED: regex-limits -->

Anchors, alternation, character classes and bounded repeats are unaffected: `^/blog/`, `\.pdf$`, `^form_(start|submit)$` and `^[(](direct|organic)[)]$` all run. A repeat with two counts writes its comma as `%2C`: `{2%2C4}`.

## Reading the tables

The metrics are grouped as the report editor groups them. Each row gives:

| Column | What it is |
|---|---|
| Name | What a report definition, a URL or the REST API uses |
| Label | What the screens show |
| Computed as | How the cube rows become the number |
| Type | How the value is formatted |

The dimensions are grouped by family, the groups the table's dimension picker shows. **Reads** is the cube column the dimension reads, or "computed" when it is derived from other columns at query time.

> The tables below are generated from the code. To change one, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: metrics -->

### Ecommerce

| Name | Label | Description | Computed as | Type |
|---|---|---|---|---|
| `ecommerceConversionRate` | Ecommerce Conversion Rate | The share of sessions that completed a purchase. | `purchasingSessions` ÷ `sessions` | `percentage` |
| `netRevenue` | Net Revenue | Revenue less refunds, excluding tax and shipping. | `transactionRevenue` − `refundAmount` | `currency` |
| `purchasingSessions` | Purchasing Sessions | The number of sessions that included a purchase. | Distinct `session_id` where `event_type` = `purchase` | `integer` |
| `refundAmount` | Refund Amount | The amount refunded, excluding tax and shipping. | Sum of `revenue` where `event_type` = `refund` | `currency` |
| `refunds` | Refunds | The number of refunds. | Count of events where `event_type` = `refund` | `integer` |
| `revenuePerSession` | Revenue Per Session | Revenue divided by the number of sessions. | `transactionRevenue` ÷ `sessions` | `currency` |
| `revenuePerTransaction` | Average Order Value | Revenue divided by the number of purchases. | `transactionRevenue` ÷ `transactions` | `currency` |
| `revenuePerUser` | Revenue Per User | Revenue divided by the number of users. | `transactionRevenue` ÷ `totalUsers` | `currency` |
| `shippingRevenue` | Shipping | Total shipping charged on completed purchases. | Sum of `shipping` where `event_type` = `purchase` | `currency` |
| `taxRevenue` | Tax | Total tax collected on completed purchases. | Sum of `tax` where `event_type` = `purchase` | `currency` |
| `transactionRevenue` | Revenue | Total revenue from completed purchases. | Sum of `revenue` where `event_type` = `purchase` | `currency` |
| `transactions` | Transactions | The number of completed purchases. | Count of events where `event_type` = `purchase` | `integer` |

### Goals

| Name | Label | Description | Computed as | Type |
|---|---|---|---|---|
| `goalEvents` | Goal Events | The number of goal events. An event that meets several goal event definitions adds one for each. | Count of events where `is_goal_event` = `1` | `integer` |
| `goalEventsPerSession` | Goal Events Per Session | The average number of goal events per session. | `goalEvents` ÷ `sessions` | `decimal` |
| `goalEventsPerUser` | Goal Events Per User | The average number of goal events per user. | `goalEvents` ÷ `totalUsers` | `decimal` |
| `goalValue` | Goal Value | The total value of the goal events: each goal event definition's value, or the revenue of the purchase that met it. | Sum of `value` where `is_goal_event` = `1` | `currency` |

### Site Usage

| Name | Label | Description | Computed as | Type |
|---|---|---|---|---|
| `averageEngagementTimePerPageView` | Average Engagement Time Per Page View | Average time accrued per page view, in milliseconds. | `totalEngagementTime` ÷ `pageViews` | `milliseconds` |
| `averageEngagementTimePerSession` | Average Engagement Time Per Session | Average time accrued per session, in milliseconds. | `totalEngagementTime` ÷ `sessions` | `milliseconds` |
| `averageEngagementTimePerUser` | Average Engagement Time Per User | Average time accrued per user, in milliseconds. | `totalEngagementTime` ÷ `totalUsers` | `milliseconds` |
| `bounceRate` | Bounce Rate | The share of sessions that were not engaged. | `bouncedSessions` ÷ `sessions` | `percentage` |
| `bouncedSessions` | Bounced Sessions | Sessions that were not engaged. | Distinct `session_id` where `is_engaged_session` = `0` | `integer` |
| `engagedSessions` | Engaged Sessions | Sessions with ten seconds or more of engagement time, two or more page views, or a goal event. | Distinct `session_id` where `is_engaged_session` = `1` | `integer` |
| `engagedSessionsPerUser` | Engaged Sessions Per User | The average number of engaged sessions per user. | `engagedSessions` ÷ `totalUsers` | `decimal` |
| `engagementRate` | Engagement Rate | The share of sessions that were engaged. | `engagedSessions` ÷ `sessions` | `percentage` |
| `entrances` | Entrances | The number of sessions that began on a page view. Grouped by page, the number that began on each. | Count of events where `is_entrance` = `1` | `integer` |
| `eventCount` | Events | The total number of events. | Count of events | `integer` |
| `eventCountPerUser` | Events Per User | The average number of events per user. | `eventCount` ÷ `totalUsers` | `decimal` |
| `eventsPerSession` | Events Per Session | The average number of events recorded per session. | `eventCount` ÷ `sessions` | `decimal` |
| `exitRate` | Exit Rate | The share of page views that were the last in their session. | `exits` ÷ `pageViews` | `percentage` |
| `exits` | Exits | The number of sessions that ended on a page view. Grouped by page, the number that ended on each. | Count of events where `is_exit` = `1` | `integer` |
| `formStarts` | Form Starts | The number of times a visitor began filling in a form. | Count of events where `event_type` = `form_start` | `integer` |
| `formSubmitRate` | Form Submit Rate | Form submits as a share of form starts. | `formSubmits` ÷ `formStarts` | `percentage` |
| `formSubmits` | Form Submits | The number of times a form was submitted. | Count of events where `event_type` = `form_submit` | `integer` |
| `newUsers` | New Users | Users whose first session this is. | Distinct `visitor_id` where `prior_sessions` = `0` | `integer` |
| `pageViews` | Page Views | The total number of pages viewed. | Count of events where `event_type` = `page_view` | `integer` |
| `pageViewsPerSession` | Pages Per Session | The average number of pages viewed per session. | `pageViews` ÷ `sessions` | `decimal` |
| `pageViewsPerUser` | Page Views Per User | The average number of pages viewed per user. | `pageViews` ÷ `totalUsers` | `decimal` |
| `scrolledUsers` | Scrolled Users | The number of distinct users who scrolled a page. | Distinct `visitor_id` where `event_type` = `scroll` | `integer` |
| `sessions` | Sessions | The number of sessions. | Distinct `session_id` | `integer` |
| `sessionsPerUser` | Sessions Per User | The average number of sessions per user. | `sessions` ÷ `totalUsers` | `decimal` |
| `totalEngagementTime` | Total Engagement Time | Time accrued on pages, in milliseconds, including time on the last page of a session. | Sum of `engagement_msec` | `milliseconds` |
| `totalUsers` | Total Users | The number of distinct users. | Distinct `visitor_id` | `integer` |

<!-- END GENERATED: metrics -->

<!-- BEGIN GENERATED: dimensions -->

### Commerce

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `currencyCode` | Currency | The ISO 4217 currency the revenue on this row is denominated in. | `currency` | `string` |
| `transactionId` | Transaction ID | The order id the purchase or refund was recorded under. | `transaction_id` | `string` |

### Content

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `contentGroup` | Content Group | The grouping the author assigned to the page. | `content_group` | `string` |
| `fullPageUrl` | Full Page URL | The page's URL without its scheme: host, path and query string. | computed | `string` |
| `hostName` | Host Name | The host the page was served from. | `host` | `string` |
| `landingPage` | Landing Page | The path of the session's first page. | `landing_page_path` | `string` |
| `landingPageLocation` | Landing Page URL | The complete URL of the session's first page. | `landing_page_location` | `string` |
| `landingPagePlusQuery` | Landing Page + Query String | The path of the session's first page with its query string. | computed | `string` |
| `landingPageQuery` | Landing Page Query | The query string of the session's first page. | `landing_page_query` | `string` |
| `landingPageTitle` | Landing Page Title | The title of the session's first page. | `landing_page_title` | `string` |
| `nextPagePath` | Next Page Path | On a page view, the path of the page viewed after it in the session, or (exit) on the last. Empty on the newest page of a session that is still open. | `next_page_path` | `string` |
| `pageDepth` | Page Depth | Which page of the session the event happened on: 1 for the landing page, 2 for the next, and so on. | `page_depth` | `integer` |
| `pageLocation` | Page URL | The complete URL of the page, query string included. | `page_location` | `string` |
| `pagePath` | Page Path | The path of the page, without its host or query string. | `page_path` | `string` |
| `pagePathPlusQuery` | Page Path + Query String | The path of the page with its query string, as it would be typed. | computed | `string` |
| `pageQuery` | Page Query | The query string of the page, without its leading question mark. | `page_query` | `string` |
| `pageReferrer` | Page Referrer | The page the user arrived from. | `referer_url` | `string` |
| `pageTitle` | Page Title | The title of the page as it was at the time of the event. | `page_title` | `string` |
| `previousPagePath` | Previous Page Path | On a page view, the path of the page viewed before it in the session, or (entrance) on the first. | `previous_page_path` | `string` |

### Device

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `browserType` | Browser | The browser, as a name without its version. | `browser_type` | `string` |
| `browserVersion` | Browser Version | The version of that browser. | `browser_version` | `string` |
| `consentState` | Consent State | What the page declared about consent when the event was sent. | `consent_state` | `string` |
| `deviceBrand` | Device Brand | The maker of the device. | `device_brand` | `string` |
| `deviceModel` | Device Model | The model of the device. | `device_model` | `string` |
| `deviceType` | Device Type | Desktop, mobile or tablet. | `device_type` | `string` |
| `ipAddress` | IP Address | The user's address, where the install stores one. | `ip_address` | `string` |
| `language` | Language | The language the browser declared. | `language` | `string` |
| `operatingSystemWithVersion` | Operating System with Version | The operating system and its version, as one value. | computed | `string` |
| `osType` | Operating System | The operating system, as a name without its version. | `os` | `string` |
| `osVersion` | Operating System Version | The version of that operating system. | `os_version` | `string` |
| `screenResolution` | Screen Resolution | The size of the device screen, width by height in CSS pixels. | `screen_resolution` | `string` |

### Event

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `anchorX` | Anchor X | How far across the clicked element the click landed, in thousandths of its width. | `anchor_x` | `integer` |
| `anchorY` | Anchor Y | How far down the clicked element the click landed, in thousandths of its height. | `anchor_y` | `integer` |
| `clickTarget` | Click Target | Where the click led. | `target_url` | `string` |
| `clickX` | Click X | How far across the page the click landed, in pixels. | `click_x` | `integer` |
| `clickY` | Click Y | How far down the page the click landed, in pixels. | `click_y` | `integer` |
| `domElementId` | Element ID | The id attribute of the element that was clicked. | `element_id` | `string` |
| `domElementTag` | Element Tag | The tag name of the element that was clicked. | `element_tag` | `string` |
| `elementAnchor` | Element Anchor | The clicked element, as a hash of its place in the page. | `element_anchor` | `integer` |
| `eventName` | Event Name | The name of the event, such as page_view, click or session_start. | `event_type` | `string` |
| `fileExtension` | File Extension | The extension of the downloaded file, such as pdf, zip or csv. | `file_extension` | `string` |
| `fileName` | File Name | The path of the downloaded file. | `file_name` | `string` |
| `isDeepestScroll` | Deepest Scroll | Whether this scroll event is the deepest of its page view. Counting scroll events where it is Yes counts each page view that scrolled once. | `is_deepest_scroll` | `boolean` |
| `isGoalEvent` | Goal Event | Whether this event is a goal event. | `is_goal_event` | `boolean` |
| `isOutbound` | Outbound Click | Whether the click went to a host other than the page it was on. | `is_outbound` | `boolean` |
| `linkDomain` | Link Domain | The host the click led to. | `target_host` | `string` |
| `scrollDepth` | Scroll Depth | How far down the page the visitor scrolled: the deepest percentage threshold the scroll event reported. | `scroll_depth` | `integer` |
| `searchTerm` | Search Term | What the user searched this site for. | `search_term` | `string` |
| `viewportWidth` | Viewport Width | The width of the browser window when the click happened, in pixels. | `page_width` | `integer` |

### Geography

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `city` | City | The city resolved from the user's address. | `city` | `string` |
| `country` | Country | The country resolved from the user's address. | `country` | `string` |
| `countryCode` | Country Code | The ISO 3166-1 alpha-2 code of that country. | `country_code` | `string` |
| `stateRegion` | Region | The region or state resolved from the user's address. | `region` | `string` |

### Site

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `profileName` | Profile Name | The name of the Observation Profile the event was collected for, as it was when its day was last built. | `profile_name` | `string` |
| `siteId` | Profile ID | The tracking id of the Observation Profile the event was collected for. Reports cover every Profile of a Property; this breaks them out. | `site_id` | `string` |

### Time

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `date` | Date | The day the event was recorded, in the configured timezone. | `yyyymmdd` | `yyyymmdd` |
| `dateHour` | Date + Hour | The day and hour together, as 2026092518: one value that sorts chronologically. | computed | `yyyymmddhh` |
| `day` | Day of Month | The day of the month, 1 to 31. | computed | `integer` |
| `dayOfWeek` | Day of Week | The day of the week, 1 for Sunday through 7 for Saturday. | computed | `integer` |
| `dayOfYear` | Day of Year | The day of the year, 1 to 366. | computed | `integer` |
| `hour` | Hour | The hour of the day, 0 to 23, in the configured timezone. | computed | `integer` |
| `minute` | Minute | The minute of the hour, 0 to 59, in the configured timezone. | computed | `integer` |
| `month` | Month | The month of the year, 1 to 12. | computed | `integer` |
| `weekOfYear` | Week of Year | The ISO-8601 week of the year: weeks start on Monday and week 1 holds the first Thursday. | computed | `integer` |
| `year` | Year | The year the event was recorded. | computed | `integer` |
| `yearMonth` | Year / Month | The year and month together, as 202609: one value that sorts chronologically. | computed | `yyyymm` |

### Traffic source

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `attributedAd` | Attributed Ad | The ad of the attributed source. | `attributed_ad` | `string` |
| `attributedCampaign` | Attributed Campaign | The campaign of the attributed source, or the placeholder for an untagged one. | `attributed_campaign` | `string` |
| `attributedChannel` | Attributed Channel | What kind of traffic the attributed source is, by the channel rules in conf/channels.php. | `attributed_channel` | `string` |
| `attributedMedium` | Attributed Medium | The medium of the attributed source. | `attributed_medium` | `string` |
| `attributedSource` | Attributed Source | Where this session's credit goes: its own source if it arrived with tags or a referrer, otherwise the user's last campaign, search or referral visit within the attribution lookback, otherwise (direct). | `attributed_source` | `string` |
| `attributedSourceMedium` | Attributed Source / Medium | The attributed source and medium, as one value. | computed | `string` |
| `firstAd` | First Ad | The ad that acquired the user. | `acq_ad` | `string` |
| `firstCampaign` | First Campaign | The campaign that acquired the user, or the placeholder for how they arrived untagged. | `acq_campaign` | `string` |
| `firstChannel` | First Channel | What kind of traffic acquired the user, by the same channel rules. | `acq_channel` | `string` |
| `firstMedium` | First Medium | How the user arrived on the session that acquired them. | `acq_medium` | `string` |
| `firstSearchTerms` | First Search Terms | The terms the user searched for before the session that acquired them. | `acq_search_terms` | `string` |
| `firstSource` | First Source | Where the user came from on the session that acquired them. | `acq_source` | `string` |
| `firstSourceMedium` | First Source / Medium | Where the user came from and how they arrived on the session that acquired them, as one value. | computed | `string` |
| `referrerHost` | Referring Site | The host the user arrived from, as observed. Empty when it was one of the site's own pages. | `referer_host` | `string` |
| `sessionAd` | Ad | The ad this session was tagged with. | `ad` | `string` |
| `sessionCampaign` | Campaign | The campaign this session was tagged with. An untagged session is (direct), (organic), (referral) or (ai-agent), after its medium; a tagged one without a campaign is (not set). | `campaign` | `string` |
| `sessionChannel` | Channel | What kind of traffic this session was, from the channel rules in conf/channels.php: Direct, Organic Search, Organic Social, Referral, Email, Paid Search, AI Agent and the rest. | `channel` | `string` |
| `sessionMedium` | Medium | How this session arrived: the tagged medium, else organic from a search engine, ai-agent from an AI assistant, referral from any other site, or (none) for a direct visit. | `medium` | `string` |
| `sessionSearchTerms` | Search Terms | The terms the user searched for before this session. | `search_terms` | `string` |
| `sessionSource` | Source | Where this session came from: the tag if there was one, otherwise the referring host without a leading www. | `source` | `string` |
| `sessionSourceMedium` | Source / Medium | Where this session came from and how it arrived, as one value. | computed | `string` |
| `taggedCampaign` | Tagged Campaign | The campaign named by the session's landing URL, as collected. | `session_tagged_campaign` | `string` |
| `taggedMedium` | Tagged Medium | The medium named by the session's landing URL, as collected. | `session_tagged_medium` | `string` |
| `taggedSource` | Tagged Source | The source named by the session's landing URL, as collected. | `session_tagged_source` | `string` |

### Visit

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `isEngagedSession` | Engaged Session | Whether the session was engaged: ten seconds or more of engagement time, two or more page views, or a goal event. | `is_engaged_session` | `boolean` |
| `sessionId` | Session ID | The identifier of the session the event belongs to. | `session_id` | `string` |
| `sessionStartTime` | Visit Start | When the session started, to the second, in the configured timezone. | `session_start_ts` | `datetime` |

### Visitor

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `clientId` | Client ID | The identifier OWA assigned to the user. | `visitor_id` | `string` |
| `newVsReturning` | New vs Returning | Whether the session was the user's first. | `new_vs_returning` | `string` |
| `priorSessionCount` | Prior Sessions | How many sessions the user had before this one. | `prior_sessions` | `integer` |
| `userId` | User ID | The identifier the site declared for the person. | `user_id` | `string` |

<!-- END GENERATED: dimensions -->
