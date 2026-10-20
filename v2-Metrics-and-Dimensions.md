> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Metrics & Dimensions|Metrics-&-Dimensions]].

Every 2.0 metric and dimension reads a Property's reporting cube (see [[Data Model|v2-Data-Model]]), so any metric can be broken down by any dimension. Custom dimensions are added per Property and are not listed here; see [[Custom Dimensions|v2-Custom-Dimensions]].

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
| `goalConversionRatePerSession` | Goal Conversion Rate Per Session | The share of sessions that included a goal conversion. | `goalConversions` ÷ `sessions` | `percentage` |
| `goalConversionRatePerUser` | Goal Conversion Rate Per User | The share of users who triggered a goal conversion. | `goalConversions` ÷ `totalUsers` | `percentage` |
| `goalConversions` | Goal Conversions | The number of events that met a goal condition. | Count of events where `is_goal_event` = `1` | `integer` |

### Site Usage

| Name | Label | Description | Computed as | Type |
|---|---|---|---|---|
| `averageEngagementTimePerPageView` | Average Engagement Time Per Page View | Average time accrued per page view, in milliseconds. | `totalEngagementTime` ÷ `pageViews` | `milliseconds` |
| `averageEngagementTimePerSession` | Average Engagement Time Per Session | Average time accrued per session, in milliseconds. | `totalEngagementTime` ÷ `sessions` | `milliseconds` |
| `averageEngagementTimePerUser` | Average Engagement Time Per User | Average time accrued per user, in milliseconds. | `totalEngagementTime` ÷ `totalUsers` | `milliseconds` |
| `bounceRate` | Bounce Rate | The share of sessions that were not engaged. | `bouncedSessions` ÷ `sessions` | `percentage` |
| `bouncedSessions` | Bounced Sessions | Sessions that were not engaged. | Distinct `session_id` where `is_engaged_session` = `0` | `integer` |
| `engagedSessions` | Engaged Sessions | Sessions that lasted ten seconds or more, had two or more page views, or met a goal. | Distinct `session_id` where `is_engaged_session` = `1` | `integer` |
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
| `totalEngagementTime` | Total Engagement Time | Time accrued on pages, in milliseconds. Includes final-page dwell, which 1.x cannot measure. | Sum of `engagement_msec` | `milliseconds` |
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
| `fullPageUrl` | Full Page URL | The page's URL without its scheme -- host, path and query string. | computed | `string` |
| `hostName` | Host Name | The host the page was served from. | `host` | `string` |
| `landingPage` | Landing Page | The path of the session's first page. | `landing_page_path` | `string` |
| `landingPageLocation` | Landing Page URL | The complete URL of the session's first page. | `landing_page_location` | `string` |
| `landingPagePlusQuery` | Landing Page + Query String | The path of the session's first page with its query string. | computed | `string` |
| `landingPageQuery` | Landing Page Query | The query string of the session's first page. | `landing_page_query` | `string` |
| `landingPageTitle` | Landing Page Title | The title of the session's first page. | `landing_page_title` | `string` |
| `pageLocation` | Page URL | The complete URL of the page, query string included. | `page_location` | `string` |
| `pagePath` | Page Path | The path of the page, without its host or query string. | `page_path` | `string` |
| `pagePathPlusQuery` | Page Path + Query String | The path of the page with its query string, as it would be typed. | computed | `string` |
| `pageQuery` | Page Query | The query string of the page, without its leading question mark. | `page_query` | `string` |
| `pageReferrer` | Page Referrer | The page the user arrived from. | `referer_url` | `string` |
| `pageTitle` | Page Title | The title of the page as it was at the time of the event. | `page_title` | `string` |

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
| `clickTarget` | Click Target | Where the click led. | `target_url` | `string` |
| `clickX` | Click X | How far across the page the click landed, in pixels. | `click_x` | `integer` |
| `clickY` | Click Y | How far down the page the click landed, in pixels. | `click_y` | `integer` |
| `domElementId` | Element ID | The id attribute of the element that was clicked. | `element_id` | `string` |
| `domElementTag` | Element Tag | The tag name of the element that was clicked. | `element_tag` | `string` |
| `eventName` | Event Name | The name of the event -- page_view, click, session_start. | `event_type` | `string` |
| `fileExtension` | File Extension | The extension of the downloaded file -- pdf, zip, csv. | `file_extension` | `string` |
| `fileName` | File Name | The path of the downloaded file. | `file_name` | `string` |
| `isGoalEvent` | Goal Event | Whether this event met a goal condition. | `is_goal_event` | `boolean` |
| `isOutbound` | Outbound Click | Whether the click went to a host other than the page it was on. | `is_outbound` | `boolean` |
| `linkDomain` | Link Domain | The host the click led to. | `target_host` | `string` |
| `scrollDepth` | Scroll Depth | How far down the page the visitor scrolled: the deepest percentage threshold reached on the page view. | `scroll_depth` | `integer` |
| `searchTerm` | Search Term | What the user searched this site for. | `search_term` | `string` |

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
| `siteId` | Site ID | The Profile the event was collected for. | `site_id` | `string` |

### Time

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `date` | Date | The day the event was recorded, in the configured timezone. | `yyyymmdd` | `yyyymmdd` |
| `dateHour` | Date + Hour | The day and hour together, as 2026092518 -- one value that sorts chronologically. | computed | `integer` |
| `day` | Day of Month | The day of the month, 1 to 31. | computed | `integer` |
| `dayOfWeek` | Day of Week | The day of the week, 1 for Sunday through 7 for Saturday. | computed | `integer` |
| `dayOfYear` | Day of Year | The day of the year, 1 to 366. | computed | `integer` |
| `hour` | Hour | The hour of the day, 0 to 23, in the configured timezone. 1.x stored no hour at all. | computed | `integer` |
| `minute` | Minute | The minute of the hour, 0 to 59, in the configured timezone. | computed | `integer` |
| `month` | Month | The month of the year, 1 to 12. | computed | `integer` |
| `weekOfYear` | Week of Year | The ISO-8601 week of the year: weeks start on Monday and week 1 holds the first Thursday. | computed | `integer` |
| `year` | Year | The year the event was recorded. | computed | `integer` |
| `yearMonth` | Year / Month | The year and month together, as 202609 -- one value that sorts chronologically. | computed | `yyyymm` |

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
| `sessionChannel` | Channel | What kind of traffic this session was -- Direct, Organic Search, Organic Social, Referral, Email, Paid Search, AI Agent and the rest -- from the channel rules in conf/channels.php. | `channel` | `string` |
| `sessionMedium` | Medium | How this session arrived: the tagged medium, else organic, referral, ai-agent or (none) for a direct visit. | `medium` | `string` |
| `sessionSearchTerms` | Search Terms | The terms the user searched for before this session. | `search_terms` | `string` |
| `sessionSource` | Source | Where this session came from -- the tag if there was one, otherwise the referring host without a leading www. | `source` | `string` |
| `sessionSourceMedium` | Source / Medium | Where this session came from and how it arrived, as one value. | computed | `string` |
| `taggedCampaign` | Tagged Campaign | The campaign named by the landing URL, as collected. | `tagged_campaign` | `string` |
| `taggedMedium` | Tagged Medium | The medium named by the landing URL, as collected. | `tagged_medium` | `string` |
| `taggedSource` | Tagged Source | The source named by the landing URL, as collected. | `tagged_source` | `string` |

### Visit

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `isEngagedSession` | Engaged Session | Whether the session was engaged: ten seconds, two page views, or a goal. | `is_engaged_session` | `boolean` |
| `sessionId` | Session ID | The identifier of the session the event belongs to. | `session_id` | `string` |

### Visitor

| Name | Label | Description | Reads | Type |
|---|---|---|---|---|
| `clientId` | Client ID | The identifier OWA assigned to the user. | `visitor_id` | `string` |
| `newVsReturning` | New vs Returning | Whether the session was the user's first. | `new_vs_returning` | `string` |
| `priorSessionCount` | Prior Sessions | How many sessions the user had before this one. | `prior_sessions` | `integer` |
| `userId` | User ID | The identifier the site declared for the person. | `user_id` | `string` |

<!-- END GENERATED: dimensions -->
