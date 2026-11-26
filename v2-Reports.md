> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Reports|Reports]].

This page covers how to find and read a report, how to change what it shows, how to build your own reports and funnels, the capabilities each role has, and every report OWA ships.

A report is always of one **Property**, and covers every Observation Profile in it. To see one Profile on its own, group or filter by the **Profile ID** or **Profile Name** dimension (see [[Metrics and Dimensions|v2-Metrics-and-Dimensions]]).

Reports read the Property's reporting cube, which the scheduler builds. Until the first build, a report shows a notice in place of its data, with links to the Property's **Observation Profiles** and, if you have `edit_modules`, its **Reporting Cube status**. See [[Reporting Cubes|v2-Reporting-Cubes]].

## Opening a report

Choose a report from the navigation, or open its URL:

```
index.php?owa_do=base.report&owa_reportId=pages&owa_propertyId=<property id>
```

| Parameter | What it does |
|---|---|
| `owa_reportId` | The report's id, from the [tables below](#reports-owa-ships). A custom report's id is `custom-` followed by its number. |
| `owa_propertyId` | The Property. Without one, OWA opens the Property you last reported on, if you can still see it, or else the first one you can see. |
| `owa_siteId` | A Profile's tracking id. Opens the Property that Profile belongs to. |
| `owa_period` | A predefined period, such as `last_thirty_days`. See [Choosing the date range](#choosing-the-date-range). |
| `owa_startDate`, `owa_endDate` | A date range, each as `YYYYMMDD`. Give both or neither. |

A period that is not on the list is refused with an error. It is not replaced by the default.

To open a report, the **Ecommerce** reports included, you need the `view_reports` capability on a Profile of the Property.

## The navigation

The navigation has two parts:

- **The rail** down the left edge lists the sections: one per group of reports, then **Custom Reports**, then **Settings** at the foot.
- **The column** beside the rail lists the reports in the current section. **Overview** opens the section's own report. **Dashboard**, **Realtime** and **Goals** are single reports and have no column.

Hover over another section in the rail to see its reports without leaving the page. The chevron at the top of the column hides it, and your browser remembers the choice.

On a narrow screen the navigation and the Property chooser move into a menu that opens from the menu button in the header.

## Choosing the Property

The Property chooser is in the header, beside the logo. It shows the Organization, the current Property and its domain. Open it to see two columns:

| Column | What it lists |
|---|---|
| **Organization** | The Organization, with an **edit** link if you have `edit_settings`. |
| **Properties** | Every Property you can see, each with an **edit** link if you have `edit_sites`. **add new** creates a Property, shown if you have `create_properties`. |

Choosing a Property opens its **Dashboard**.

## Choosing the date range

The date range button is at the right of the report's title and shows the current period. Select it to open the panel:

- On the left, the predefined periods: the **Relative** ones, counted from today, then **Custom date range** under **Fixed**.
- On the right, the **Start date** and **End date** above a calendar. A predefined period's dates are shown and cannot be changed. With **Custom date range**, type the dates or select a start day and then an end day on the calendar.

Select **Apply** to show the report for that period, or **Cancel** to leave it as it was. On a phone the panel opens as a sheet from the bottom of the screen.

![The date range panel: the predefined periods, and the start and end dates above the calendar](images/v2/reports-period-picker.png)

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

Days are calendar days in the installation's configured timezone (the `timezone` setting). A report opened with no period shows the `default_reporting_period` setting, which is `last_seven_days` unless you change it. See [[Settings|v2-Settings]].

When the range is a single day, trend charts are drawn by hour.

### "Data as of"

When the range includes today or yesterday, the header shows **Data as of** and the time the cube was last built. Those are the days a scheduled build still rewrites. The line also warns when the scheduled build is not running or the last build stopped on this Property's cube. If you have `edit_modules`, the warning links to the details. See [[Reporting Cubes|v2-Reporting-Cubes]].

## Reading a report

### Overview reports

**Dashboard** and the **Overview** of **Traffic**, **Visitors**, **Content** and **Ecommerce** are made of cards:

- A **trend** across the top: the period's totals for a few metrics, with a chart of one of them.
- **Table cards**: one metric by one dimension, ten rows, each with a bar against the largest row. Above the rows, the card says what it counts and any filter of its own (for example "Sessions by Source, where Medium is referral"), then the metric's total over every row, not only the ten shown. When the report is compared, the change sits beside the total.
- **Share charts**: each value of one dimension as its share of one metric. The five largest get a row each, and the rest are summed into **Other**.

A table card that summarizes another report has a **Full report** link at its foot. Other widgets have a **View Full Report** link beside their title.

The Dashboard ends with **Most Recent Visits**, a table of the ten latest visits, newest first: when each started (**Visit Start**), the visitor's address, landing page, source / medium, location and prior sessions. Its full report is **Latest Visits**.

![The Dashboard: the rail, the Property chooser, the date range, the trend card and the cards below it](images/v2/reports-dashboard.png)

### Detail reports

Most other reports show a trend chart with a box per metric under it, then a full-width table.

A report without fixed metrics ("The Property's metric sets" in the tables below) has a tab for each way the Property can be measured:

<!-- BEGIN GENERATED: report-metric-sets -->

| Tab | Shown when | Metrics |
|---|---|---|
| **Site Usage** | Always | Sessions, Engagement Rate, Pages Per Session, Average Engagement Time Per Session, Total Users |
| **Goals** | The Property has an active goal event definition | Sessions, Goal Events, Goal Value, Goal Events Per Session |
| **e-commerce** | `enableEcommerceReporting` is on for the Property | Sessions, Transactions, Revenue, Revenue Per Session, Average Order Value, Ecommerce Conversion Rate |

<!-- END GENERATED: report-metric-sets -->

### The table

A full-width table is an explorer. Your changes apply to the table on the page and are not saved. Reloading the page or changing the date range returns it to the report's own grouping.

| To | Do this |
|---|---|
| Sort | Select a column heading. A metric sorts largest first and a dimension A to Z. Select it again to reverse. |
| Group by another dimension | Select the first dimension's heading. Its panel has **Sort A to Z**, **Sort Z to A** and the **Dimension**, which opens the field chooser. |
| Add a second dimension | Select **+** beside the last dimension heading: it opens the field chooser. Select **×** on the second heading to remove it. |
| Filter the rows | Select **Filter**, choose a **Field** in the field chooser, a **Condition** and a **Value**, then select **Add filter**. |
| Remove a filter | Select **×** on its chip. |
| Page through | Use **Rows per page**, **Go to**, and the arrows beside the row count. |

<!-- BEGIN GENERATED: report-table-limits -->

| Control | Offers |
|---|---|
| **Rows per page** | 10, 25, 50 or 100 |
| Dimension pickers in the headings | On a table grouped by up to 2 dimensions |

<!-- END GENERATED: report-table-limits -->

A table that groups by more dimensions than the headings offer, such as **Latest Visits**, has plain headings.

### The field chooser

Every place that picks a metric or dimension, in a table, a filter, the report editor and the goal and funnel builders, uses the same chooser:

- It opens on the **groups** (a dimension's family, a metric's group), each with how many fields it has and a check if one of them is chosen. Select a group to see its fields; the row at the top goes back.
- **Search**, on the groups, covers every group: a field's label, its description and its API name.
- Select a field's **name** to choose it. The chooser closes. Esc, or a click outside it, closes it without a choice.
- Inside a group, a panel beside the list describes the field under the pointer: what it holds, its group and type, how it filters, whether a metric's rows add up to its total, and its API name. On a phone the chooser is a sheet from the bottom with the panel under the list: the **ⓘ** at the end of a row shows that field there, and the panel's chevron shows or hides its type and API name.
- Keys: the arrows move, Enter or → opens a group, ← or Backspace goes back, Enter chooses.

The table's **Filter** offers dimensions and metrics in one list, under a **Dimensions** and a **Metrics** heading; so do the funnel and recordings segment filters. Every other chooser offers one kind.

The filter conditions depend on the field:

<!-- BEGIN GENERATED: report-table-conditions -->

| Field | Conditions |
|---|---|
| A text dimension | **Contains**, **Is**, **Is not**, **Has a value**, **Is not set** |
| A number dimension | **Is**, **Is not**, **Greater than**, **Less than** |
| A date dimension | **Is**, **Before**, **After** |
| A Yes/No dimension | **Is** |
| A metric | **Greater than**, **Less than**, **Equals** |

<!-- END GENERATED: report-table-conditions -->

A row must match every filter. A value cannot contain a comma.

The first row is the **Total** for the period. For a metric that adds up, such as Sessions or Page Views, each row also shows its share of the total.

In some tables a row's value links to a report about it. On **Entry Pages** and **Exit Pages**, a page opens **Page Detail** for that page.

![The Pages report table with the Change dimension panel open](images/v2/reports-table-explorer.png)

### Row actions

Some tables give each row an **Actions** menu beside its first value. An action with a first dimension is offered only while the table is grouped first by that dimension.

<!-- BEGIN GENERATED: report-row-actions -->

| Action | Opens | Needs first dimension | Offered on |
|---|---|---|---|
| **Heatmap** (`heatmap`) | The page itself, in a new window, with its clicks drawn over it. | `pagePathPlusQuery` | **Content Overview**: the **Pages** card, **Dashboard**: the **Top Content** card, **Pages** |
| **Heatmap** (`pathHeatmap`) | The page at the path, in a new window, with the clicks of every query string of it drawn over it. | `pagePath` | **Content Overview**: the **Pages** card, **Dashboard**: the **Top Content** card, **Pages** |
| **Element clicks** (`clicks`) | Dom Clicks for the page's path: clicks by element id and tag. | — | **Content Overview**: the **Pages** card, **Dashboard**: the **Top Content** card, **Pages** |
| **Previous and next pages** (`paths`) | Page Detail for the page's path: its page views and sessions, and the pages viewed before and after it. | — | **Content Overview**: the **Pages** card, **Dashboard**: the **Top Content** card, **Pages** |
| **Recordings** (`recordings`) | Recordings, filtered to the page's path. | — | **Content Overview**: the **Pages** card, **Dashboard**: the **Top Content** card, **Pages**. Needs the Domstream module |

<!-- END GENERATED: report-row-actions -->

### The heatmap

**Heatmap** opens the page at its Profile's domain and draws the clicks recorded on it in the report's date range. On a table grouped by **Page Path**, as **Pages** and **Top Content** are, it opens the path with no query string and draws the clicks of every query string of it, so a link's tracking parameters, such as an email's subscriber id, do not split one page's clicks. On a table grouped by **Page Path + Query String**, it opens that exact page and draws only its clicks. Each click is drawn on the element it landed on, at the point inside it. A click with no recorded element is drawn at its page position, and only when the window it was made in was as wide as yours.

The page must carry the OWA tracking tag, because the tracker draws the overlay, and be served from the domain of one of the Property's Profiles; `www.example.com` and `example.com` count as the same domain. The link holds a token that lets the page fetch its click data from OWA for a few minutes. Open the heatmap from the report each time rather than saving its address.

## Custom reports

**Custom Reports** in the rail lists the reports and funnels people have built. Its column has **All reports**, then up to ten of your favorites.

A custom report or funnel belongs to the Property it was built on, and the list shows the chosen Property's alone. It shows that Property's data for the date range in the header, like any other report. A link to it that names another Property answers **not found**.

### The Custom Reports list

| Control | What it does |
|---|---|
| **All**, **Just mine**, **Favorites** | Which reports to list. An administrator sees every report. Everyone else sees their own and the shared ones. |
| Star | Adds the report to your favorites, or removes it. Favorites sort to the top and appear in the column. |
| Column headings | Sort by **Report**, **Type**, **Created by** or **Last updated**. The default is newest first. |
| **New** | Asks **What do you want to make?**: a **Report** or a **Funnel**. Shown if you have `edit_reports`. |

A **Shared** tag marks a report that is in everyone's list. **Can't be drawn** marks one whose definition no longer resolves; hover over the tag for the reason. A custom report or funnel opens for its author, for administrators (`edit_users`), and for anyone else who can view reports on its Property only while it is shared. To anyone else it is not found. Turning sharing off closes it to them again, links already sent included.

On an open custom report, the star beside the title adds it to your favorites, and the pencil (**Edit report**, or **Edit visualization** on a funnel) opens the editor. Only the report's creator, or a user with `edit_users`, sees the pencil.

### Building a report

You need the `edit_reports` capability, which only the `admin` role has by default. See [Capabilities](#capabilities).

1. Select **New**, then **Report**.
2. Enter a **Report name**. Turn on **Shared in everyone's list** if everyone who can view reports on the Property should see it in their list and open it.
3. Select **Add a widget** and choose a type.
4. In **Widget settings**, choose the widget's **Metrics** and **Dimensions** with **+ Add metric** and **+ Add dimension**, one field each time; each shows as a chip with an **×**, in the order chosen. At the widget's limit **+ Add** is turned off. Optionally set its **Name**, **Width**, **Height**, **Sort** and **Filters**, the report each row opens (**Rows link to**), and a **Full report link** with its **Link text**.
5. Select **Apply**. To move a widget in the **Layout**, drag it or use the arrow keys.
6. Select **Save report**. It is available once the report has a widget.

<!-- BEGIN GENERATED: report-widgets -->

| Widget type | What it draws | Metrics | Dimensions | Width when added |
|---|---|---|---|---|
| **Table** (`grid`) | A full-width table. Several metrics and dimensions, and the reader can regroup and filter it. | Up to 4 | Up to 4 | Full, always |
| **Table card** (`grid-card`) | A narrow table of one metric by one dimension. No controls; its rows can link to the report that details them. | 1 | 1 | Half |
| **Share chart** (`pie`) | Each value of one dimension as its share of one metric, ranked, with the rest as Other. | 1 | 1 | Half |
| **Trend chart** (`trend`) | One metric over time as a chart, with a box per metric under it. Always by date; a dimension added to it draws a line per value. | Up to 4 | Date, plus up to 1 more | Full |
| **Trend card** (`trend-card`) | A half-width trend chart: its totals sit above the chart, it cannot be broken out by a dimension, and it names its own metrics. | Up to 4 | Date only | Half |
| **Info boxes** (`metric-boxes`) | Totals for the period, one box per metric. | Up to 4 | None | Full |

A report holds up to 10 widgets. Widths are **Third**, **Half**, **Two thirds** and **Full**; heights are **Short** and **Tall**.

<!-- END GENERATED: report-widgets -->

**Delete this report**, at the foot of the editor, deletes the report permanently.

![The report editor with the Widget settings panel open on a trend chart](images/v2/reports-custom-report-editor.png)

### Funnels

A funnel counts how many people reached each step of a path, in order, and where they left. You need the `edit_reports` capability to build one.

1. Select **New**, then **Funnel**.
2. Enter a **Funnel name**.
3. Under **Steps**, select **Add a step** for each step. Each step is an event, and optionally conditions it must meet, all or any. A new step starts as a `page_view` with a **Page path** condition. Drag a step, or use the arrow keys, to reorder it.
4. Optionally add **Filters**. A filter applies to every step.
5. Check the **Preview**, which counts the sessions that reached each step in the last 30 days. A count the database refuses, or that runs past 60 seconds, draws no counts: the funnel shows **The database could not count this funnel in time. Try a shorter period or fewer conditions.** The funnel report does the same.
6. Select **Save funnel**.

| Rule | Detail |
|---|---|
| Steps | One to ten |
| The event | Picked in the field chooser, as a goal's is: one of the **Built-in events**, or under **Your events** one the Property's sites sent in the last 90 days, or **Another event of yours…** and a name you type. See [[Goals\|v2-Goals#the-event-that-counts]] |
| Conditions | At most 10 per step. Only properties the chosen event carries, plus the Property's [[custom dimensions\|v2-Custom-Dimensions]]. A step with no conditions matches every event of that name. |
| A **Page path** condition | A path such as `/basket`. A full URL is refused under exact, not and begins-with comparisons, and a `?` under exact and not: test the query string with **Page query**. The path is folded as stored paths are: the trailing slash and a directory index file such as `index.html` are dropped. |

The funnel report draws a bar per step, scaled against the first step, with each step's count, the share that continued from the step before, and drop-off. Its **Completion Rate** is the share of those who reached the first step that reached the last. **Counting** switches between **Visitors**, which counts each visitor's whole history, and **Visits**, which counts within one visit.

![The funnel builder with three page_view steps and the Preview](images/v2/reports-funnel-builder.png)


## Capabilities

What a user may do follows from their role. These are the defaults; an install changes them with the `capabilities` setting in its config file. A capability that needs access to the Profile is held only on the Profiles the user has been given. An `admin` has access to every Profile.

<!-- BEGIN GENERATED: capabilities -->

| Capability | Roles that have it by default | Needs access to the Profile |
|---|---|---|
| `install_schema` | `admin`, `analyst`, `viewer`, `everyone` | No |
| `view_site_list` | `admin`, `analyst`, `viewer` | No |
| `view_reports` | `admin`, `analyst`, `viewer` | Yes |
| `edit_settings` | `admin` | No |
| `edit_sites` | `admin` | Yes |
| `create_properties` | `admin` | No |
| `edit_users` | `admin` | No |
| `edit_modules` | `admin` | No |
| `edit_reports` | `admin` | No |
| `edit_own_email` | `admin` | No |

<!-- END GENERATED: capabilities -->

## Reports OWA ships

The reports below are listed in the order the navigation shows them. Most are defined as JSON files in a module's `reports` directory. **Realtime** and **Recordings** are drawn by their own controllers. The JSON format is described on [[Report Definitions|v2-Report-Definitions]].

"The Property's metric sets" means the report has the tabs described under [Detail reports](#detail-reports).

> The tables below are generated from the code. To change one, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: reports -->

### Dashboard

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Dashboard | `dashboard` | The Property's users, page views and engagement, with its top events, pages, channels, sources and visits. | `eventName`, `newVsReturning`, `attributedChannel`, `pagePath`, `sessionSource`, `sessionStartTime`, `ipAddress`, `landingPage`, `sessionSourceMedium`, `city`, `country`, `priorSessionCount` | `sessions`, `totalUsers`, `pageViews`, `pageViewsPerSession`, `engagementRate`, `averageEngagementTimePerSession`, `eventCount` | — |

### Realtime

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Realtime | `realtime` | Activity on the Property in the last thirty minutes, read from incoming events as they arrive and refreshed while the page is open. | Rendered by `base.reportRealtime` | — | — |

### Traffic

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Traffic | `traffic` | Where sessions came from: channels, campaigns, sources, referring sites and landing pages. | `landingPage`, `attributedChannel`, `attributedCampaign`, `attributedSourceMedium`, `sessionSource` | `sessions`, `totalUsers` | — |
| Channels | `channels` | Sessions by the channel of their attributed source: Direct, Organic Search, Referral, Paid Search and the rest. | `attributedChannel` | The Property's metric sets | — |
| Search Terms | `keywords` | Sessions from organic search by the search terms that brought them and the search engine. | `sessionSearchTerms`, `sessionSource` | The Property's metric sets | `sessionChannel==Organic Search` |
| User Acquisition | `user-acquisition` | New and total users by the channel and source / medium that first acquired them. | `firstChannel`, `firstSourceMedium` | `newUsers`, `totalUsers`, `sessions` | — |
| Search Engines | `search-engines` | Sessions from organic search, by search engine. | `sessionSource` | The Property's metric sets | `sessionChannel==Organic Search` |
| Referring Web Sites | `referring-sites` | Sessions referred by other web sites, by referring host. | `sessionSource` | The Property's metric sets | `sessionMedium==referral` |
| Campaigns | `campaigns` | Sessions by attributed campaign, for sessions credited to a campaign. | `attributedCampaign`, `attributedSourceMedium` | The Property's metric sets | `attributedCampaign!=(not set)`; `attributedCampaign!~^[(](direct\|organic\|ai-agent\|referral)[)]$` |
| Ad Performance | `ads` | Sessions by the ad of their attributed source, for sessions credited to an ad. | `attributedAd` | The Property's metric sets | `attributedAd!=(not set)` |
| Model Comparison | `model-comparison` | Goal events, their value, transactions and revenue credited to the channel that first acquired the user, beside the channel credited by the last touch in the attribution window. | `firstChannel`, `attributedChannel` | `goalEvents`, `goalValue`, `transactions`, `transactionRevenue` | — |
| Creative Performance | `creative-performance` | Sessions by attributed ad and the landing page it led to. | `attributedAd`, `landingPage` | The Property's metric sets | — |

### Visitors

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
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

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Content | `content` | What was viewed: top pages, the elements clicked on them, and the pages sessions started and ended on. | `pagePath`, `domElementId`, `landingPage` | `sessions`, `pageViews`, `pageViewsPerSession`, `eventCount`, `exits` | — |
| Pages | `pages` | Page views and sessions by page path, every query string of a path counted as that path. Each page leads to its heatmap, its element clicks, its recordings and the pages before and after it. | `pagePath` | `pageViews`, `sessions` | — |
| Page Types | `page-types` | Sessions and page views by content group. | `contentGroup` | `sessions`, `pageViews` | — |
| Entry Pages | `entry-pages` | Sessions by landing page, with bounce and engagement rates. | `landingPage` | `sessions`, `bounceRate`, `engagementRate` | — |
| Exit Pages | `exit-pages` | The pages sessions ended on, with exits and exit rate. | `pagePath` | `pageViews`, `exits`, `exitRate` | — |
| Clicks | `clicks` | Click events by page and by the id of the element clicked. | `pagePath`, `domElementId` | `eventCount` | `eventName==click` |
| Scroll Depth | `scroll-depth` | How far down page views were scrolled, across the Property and by page: each page view that scrolled counts once, at the deepest threshold it reached, with the users who scrolled. | `scrollDepth`, `pagePath` | `eventCount`, `scrolledUsers` | `eventName==scroll` |
| Site Search | `site-search` | What visitors searched the Property's sites for, as searches and as the sessions that searched. | `searchTerm` | `eventCount`, `sessions` | `eventName==view_search_results` |
| Recordings | `domstreams` | Session recordings, one row per recording and newest first, with its length and its counts of clicks and key presses. | Rendered by `domstream.reportDomstreams` | — | — |
| Forms | `forms` | Forms started and submitted, across the Property and by the page the form was on, with the share of starts that were submitted. | `pagePath` | `formStarts`, `formSubmits`, `formSubmitRate` | `eventName=~^form_(start\|submit)$` |

### Ecommerce

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Ecommerce | `ecommerce` | Transactions, revenue and e-commerce conversion rate, with revenue by channel, the top orders and revenue by attributed source. | `attributedChannel`, `transactionId`, `attributedSource` | `sessions`, `transactions`, `transactionRevenue`, `ecommerceConversionRate`, `revenuePerSession`, `revenuePerTransaction` | — |
| Revenue | `revenue` | Transaction revenue by day, and by attributed channel. | `attributedChannel` | `transactionRevenue` | — |
| Transactions | `transactions` | Each transaction by order id, with its revenue, tax, shipping and refunds. | `transactionId` | `sessions`, `transactions`, `transactionRevenue`, `taxRevenue`, `shippingRevenue`, `refunds`, `refundAmount`, `netRevenue`, `revenuePerSession`, `revenuePerTransaction`, `ecommerceConversionRate` | — |
| Average Order Value | `avg-order-value` | Average revenue per transaction, by day, and by attributed channel. | `attributedChannel` | `revenuePerTransaction` | — |
| Conversion Rate | `ecommerce-conversion-rate` | The share of sessions with a transaction, by day, and by attributed channel. | `attributedChannel` | `sessions`, `ecommerceConversionRate` | — |

### Goals

| Report | Id | What it shows | Groups by | Metrics | Constrained to |
|---|---|---|---|---|---|
| Goals | `goals` | Goal events, their value and goal events per session, by day, and each goal event's count and value by channel. | `eventName`, `attributedChannel` | `sessions`, `goalEvents`, `goalValue`, `goalEventsPerSession`, `totalUsers` | — |

### Reached from other reports

These reports have no navigation entry. They open from a row or link in another report.

| Report | Id | What it shows | Groups by | Metrics | Constrained to | Linked from |
|---|---|---|---|---|---|---|
| Page Detail | `document` | Page views and sessions for one page over the period, and the pages viewed before and after it. | `previousPagePath`, `nextPagePath` | `sessions`, `pageViews` | the `pagePath` URL parameter | `content`, `dashboard`, `entry-pages`, `exit-pages`, `pages` |
| Dom Clicks | `dom-clicks` | Clicks on one page, by the id and tag of the element clicked. | `domElementId`, `domElementTag` | `eventCount` | `pagePath==` the `pagePath` URL parameter; `eventName==click` | `content`, `dashboard`, `pages` |
| Sources | `sources` | Sessions by attributed source and medium. | `attributedSourceMedium` | The Property's metric sets | — | `ecommerce`, `traffic` |

<!-- END GENERATED: reports -->
