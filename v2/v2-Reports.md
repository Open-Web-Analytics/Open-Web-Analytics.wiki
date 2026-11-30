> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Reports|Reports]].

Reports show what was tracked on a Property over a date range. How to build your own reports and funnels is on [[Custom Reports|v2-Custom-Reports]].

## The Report Screen

![The Dashboard: the rail, the Property chooser, the date range, and the Site Metrics boxes and trend chart](images/v2/reports/dashboard.png)

| Control | What it does |
|---|---|
| The rail | Down the left edge: a section for each group of reports, then **Custom Reports**, and **Settings** at the foot. Hover over a section to see its reports without leaving the page |
| The column | Beside the rail: the reports of the current section. **Overview** opens the section's own report. **Dashboard**, **Realtime** and **Goals** are single reports and have no column. The chevron at its top hides it, and your browser remembers the choice |
| The [[Property chooser\|v2-Organizations-Properties-and-Profiles#the-property-chooser]] | In the header, beside the logo. Switches to another Property |
| The [date range](#choosing-the-date-range) | At the right of the report's title |
| **[Data as of](#data-as-of)** | Under the title |
| The menu button | On a narrow screen, in the header: opens the navigation and the Property chooser |

Until the Property's [[reporting cube|v2-Reporting-Cubes]] is first built, a report shows a notice in place of its data.

## Choosing the Date Range

The date range button shows the current period. Select it to open the panel.

![The date range panel: the periods on the left, the dates and the calendar on the right](images/v2/reports/period-picker.png)

| Control | What it does |
|---|---|
| A period under **Relative** | A period counted from today, such as **Last 7 days**. Its dates show under **Date range** and cannot be typed over |
| **Custom date range** | Under **Fixed**. Type the **Start date** and **End date**, or select a start day and then an end day on the calendar |
| **Compare** | Adds a second range, chosen in the list under it: **Previous period**, **Previous period (same weekdays)**, **Previous year**, **Previous year (same weekdays)** or **Custom date range**. Its dates show under **Compared to**. The report then shows each figure's [change from that range](#comparing-two-periods) |
| **Cancel**, **Apply** | Close the panel, or show the report for the dates in it |

On a phone the panel opens as a sheet from the bottom of the screen, with the periods as buttons.

<!-- BEGIN GENERATED: report-periods-user -->

| Predefined period | Covers |
|---|---|
| Today | Today |
| Yesterday | Yesterday |
| This week (Sun – Sat) | Sunday to Saturday of the current week |
| Last 7 days | Today and the six days before it |
| Last week (Sun – Sat) | Sunday to Saturday of the previous week |
| Last 28 days | Today and the 27 days before it |
| Last 30 days | Today and the 29 days before it |
| This month | The current calendar month |
| Last month | The previous calendar month |
| Last 90 days | Today and the 89 days before it |
| This quarter | The current calendar quarter |
| This year | The current calendar year |
| Last calendar year | The previous calendar year |

<!-- END GENERATED: report-periods-user -->

Days are calendar days in the installation's timezone. A report opened without a period shows **Last 7 days**, unless an administrator [[sets another default|v2-Settings]]. When the range is a single day, trend charts are drawn by hour.

### Comparing Two Periods

With **Compare** on, the date range button also shows **Compare:** and the second range's dates.

| Compared to | Covers |
|---|---|
| **Previous period** | The same number of days, just before the range. A range of whole calendar months, such as **Last month** or **This quarter**, is compared with as many whole months before it |
| **Previous period (same weekdays)** | The range moved back by its length rounded up to whole weeks, so each day falls on the same weekday |
| **Previous year** | The same dates a year earlier. 29 February is compared with 28 February |
| **Previous year (same weekdays)** | The range 364 days earlier, so each day falls on the same weekday |
| **Custom date range** | The dates you choose |

| Where | The comparison shows as |
|---|---|
| Metric boxes and table cells | A line under the number: ▲ or ▼ and the change in percent, or **—** when the compared range has no value or a value of 0. Hover over it for the compared range's dates and value. A table row is compared with the row of the same value, such as the same page |
| Trend charts | A dashed line in the same colour, day against day: the first day of the range against the first day of the comparison. The tooltip shows both dates, both values and the change |
| Share charts, **Most Recent Visits** on the **Dashboard**, the **Latest Visits** report, **Top Orders** and **Orders** | Not shown: they cover the range only |

### "Data as of"

When the range includes today or yesterday, the header shows **Data as of** and the time the Property's [[cube|v2-Reporting-Cubes]] was last built. New events appear in reports after the next build. A warning follows when the scheduled build is not running or the last build stopped on this Property's cube; administrators see a **details** link to the cube's status.

## Overview Reports

**Dashboard** and the **Overview** of each section are made of widgets: info boxes, trend charts, table cards, share charts and tables. Each type, and the links to the full report it summarizes, are on [[Report Widgets|v2-Report-Widgets]].

## Detail Reports

Most other reports show a [[trend chart|v2-Report-Widgets#trend-chart]] with a box per metric under it, and a full-width [table](#the-table).

![The Channels report: the Site Usage tab, the trend chart of sessions by channel, the metric boxes and the top of the table](images/v2/reports/detail-report.png)

A report measured by the Property's metric sets has a tab per set above the chart:

<!-- BEGIN GENERATED: report-metric-sets -->

| Tab | Shown when | Metrics |
|---|---|---|
| **Site Usage** | Always | Sessions, Engagement Rate, Pages Per Session, Average Engagement Time Per Session, Total Users |
| **Goals** | The Property has an active goal event definition | Sessions, Goal Events, Goal Value, Goal Events Per Session |
| **Ecommerce** | **e-commerce Reporting** is on for the Property | Sessions, Transactions, Revenue, Revenue Per Session, Average Order Value, Ecommerce Conversion Rate |

<!-- END GENERATED: report-metric-sets -->

## The Table

A full-width table can be regrouped, filtered, sorted and paged. Your changes last until you reload the page or change the date range.

![The Pages table, filtered to Page Path contains /tents](images/v2/reports/table.png)

| Control | What it does |
|---|---|
| A dimension heading | Opens **Sort A to Z**, **Sort Z to A** and **Dimension**, which opens the [field chooser](#the-field-chooser) to group the table by another dimension |
| **+** after the last dimension heading | Adds a second dimension, picked in the field chooser. The **×** on the second heading removes it |
| A metric heading | The name opens the metric's description. The arrow beside it sorts by the metric, largest first; select it again to reverse |
| **Filter** | Opens **Add a filter**: a **Field**, picked in the field chooser, a **Condition** and a **Value**, then **Add filter**. The field starts as the table's first dimension. A row must match every filter. A value cannot contain a comma |
| A filter chip | Shows one filter. Its **×** removes it |
| **Rows per page**, **Go to**, and the arrows | Page through the rows |
| **Actions** beside a row's first value | See [Row actions](#row-actions) |

<!-- BEGIN GENERATED: report-table-limits -->

| Control | Offers |
|---|---|
| **Rows per page** | 10, 25, 50 or 100. A table that opens with another number of rows, such as 30 or 5, also offers that number |
| Dimension pickers in the headings | On a table grouped by up to 2 dimensions |

<!-- END GENERATED: report-table-limits -->

A table grouped by more dimensions than the headings offer, such as **Latest Visits**, has plain headings.

The first row is the **Total** for the period. For a metric that adds up, such as **Sessions** or **Page Views**, each row also shows its share of the total. In some tables a row's value opens a report about it: on **Entry Pages** and **Exit Pages**, a page opens **Page Detail** for that page.

The conditions a filter offers depend on the field:

<!-- BEGIN GENERATED: report-table-conditions -->

| Field | Conditions |
|---|---|
| A text dimension | **Contains**, **Is**, **Is not**, **Has a value**, **Is not set** |
| A number dimension | **Is**, **Is not**, **Greater than**, **Less than** |
| A date dimension | **Is**, **Before**, **After** |
| A Yes/No dimension | **Is** |
| A metric | **Greater than**, **Less than**, **Equals** |

<!-- END GENERATED: report-table-conditions -->

A filter on a channel or on **New vs Returning** takes the words the table shows. A filter on **Visit Start** compares whole days: **Before** 1 November is every session that started before that day.

## The Field Chooser

Every place that picks a metric or a dimension uses the same chooser: the table, its filters, the report and funnel editors, and goal event definitions.

![The field chooser open on the Content group, describing Page Path](images/v2/reports/field-chooser.png)

| Control | What it does |
|---|---|
| A group | Lists the group's fields. Each group shows how many fields it has, and a check when one of them is chosen. The row at the top goes back to the groups |
| **Search every group** | Finds fields in every group by name, description or API name |
| A field's name | Chooses it, and closes the chooser |
| The panel beside the list | Describes the field under the pointer: what it holds, its group and type, how it filters, whether a metric's rows add up to its total, and its API name |
| Esc, or a click outside | Closes the chooser without a choice |

The keyboard works too: the arrow keys move, Enter or → opens a group, ← or Backspace goes back, and Enter chooses. A filter's chooser lists dimensions and metrics in one list, under a **Dimensions** and a **Metrics** heading.

On a phone the chooser is a sheet from the bottom, with the panel under the list: the **ⓘ** at the end of a row shows that field in it.

## Row Actions

Some tables give each row an **Actions** menu beside its first value.

![The Actions menu of a row of the Pages table](images/v2/reports/row-actions.png)

| Action | Opens |
|---|---|
| **Heatmap** | The page, in a new window, with the [[clicks made on it\|v2-Heatmaps-and-Recordings#heatmaps]] in the date range drawn over it |
| **Element clicks** | **Dom Clicks** for the page: its clicks by the id and tag of the element clicked |
| **Recordings** | **Recordings**, filtered to the page. Offered while the [[Domstream module\|v2-Heatmaps-and-Recordings#recordings]] is active |
| **Previous and next pages** | **Page Detail** for the page: its page views and sessions, and the pages viewed before and after it |

The actions are on the **Pages** report, the **Pages** card of the **Content** overview and the **Top Content** card of the **Dashboard**.

## Funnels

A funnel report counts how many people reached each step of a path, in order, in the date range, and where they left. Someone who skips the first step is not counted; other events may come between two steps. Funnels are built in the [[funnel editor|v2-Custom-Reports#funnel-editor]] and listed with the custom reports.

![A checkout funnel of four steps](images/v2/reports/funnel.png)

| Control or figure | What it shows |
|---|---|
| **Counting:** **Visitors** or **Visits** | **Visitors** follows each visitor through the date range, across visits. **Visits** counts the steps reached within one visit |
| Filters | Count only the visits that match. A funnel saved with filters of its own says so above the chart: **Counts only where** … |
| **Completion Rate** | The share of those who reached the first step that reached the last |
| A bar | One step, scaled against the first, with its count, the share that continued from the step before, and how many dropped |
| **Funnel Steps** | The same as a table: each step's name, what it matches, the count, **Continued**, **Dropped** and **Of entry** |

A **Page path** condition takes a path such as `/basket`, without the domain or the query string; the trailing slash and an index page such as `index.html` are ignored. To test the query string, add a **Page query** condition.

When the database cannot count a funnel within 60 seconds, the report shows no counts. Try a shorter period or fewer conditions.

## Things to Keep in Mind

### Users, Sessions and Page Views

| Metric | Counts |
|---|---|
| **Total Users** | Browsers. The tracker keeps a random visitor id in a [[cookie\|v2-Privacy#cookies]], so one person on a phone and a laptop, or before and after clearing cookies, is two users |
| **New Users** | Users whose first session is in the date range |
| **Sessions** | Visits: a user's events until they [stop for 30 minutes](#when-a-session-starts-and-ends) |
| **Page Views** | Pages viewed. A page viewed twice in a session counts twice |

### When a Session Starts and Ends

A session ends when the visitor sends no event for 30 minutes, the installation's [[session length|v2-Settings]]. Their next event starts a new session, even on a page left open. A session does not end at midnight, or when the visitor arrives again from another link or campaign within the 30 minutes: it keeps the source it started with. A session that runs past midnight counts in both days.

### Engaged Sessions

A session is engaged when it has 10 seconds or more of engagement time, two or more page views, or a [[goal event|v2-Goals]]. Engagement time runs only while the page is visible and its window has the focus: a tab in the background, or a window behind another, adds none. **Engagement Rate** is the share of sessions that were engaged, and **Bounce Rate** the share that were not.

### Totals and Rows

The **Total** row counts each user and each session once, and a table counts them once in every row they belong to: a session that viewed three pages is in three rows of **Pages**. Rows of **Total Users** or **Sessions** can therefore add up to more than the total, and so can the days of a trend chart when users come back on several days. Rates and averages, such as **Engagement Rate**, are worked out for each row on its own and do not add up. The [field chooser](#the-field-chooser) panel says which kind each metric is.

### (not set) and (unknown)

**(not set)** is a row of events that carried no value for the dimension, such as **User ID** for visitors your site never named. Filter for it with **Is not set**, or leave it out with **Has a value**. [[(unknown)|v2-Channels-and-Attribution#unknown]] is a value OWA could not work out, such as the first-visit values of a user whose first visit was never recorded.

### Not Sampled

Every figure is counted from all the events in the date range. No report is estimated from a sample.

### Today's Figures

Today's figures change at each [build](#data-as-of), and so do yesterday's while sessions that began before midnight go on. A session still in progress can count as bounced at one build and as engaged at the next.

### Days and Time Zones

Days run from midnight to midnight in the installation's **Reporting Timezone**, under **Reporting** on **Settings → Server configuration → General**. A change to it applies to events recorded after the change: earlier days keep the boundaries they were recorded with, and a date range across the change mixes the two.

### What Is Left Out

Reports count the events OWA recorded. These are not recorded:

| Visitors | Set by |
|---|---|
| Browsers that send [[Do Not Track or Global Privacy Control\|v2-Privacy#do-not-track-and-global-privacy-control]] | **Honor Privacy Signals**, on by default |
| [[Automated browsers\|v2-Privacy#automated-browsers]], such as test tools | The tracker, unless the page allows them |
| Requests [[blocked as spam\|v2-Spam-Detection]], robots and crawlers included | **Spam Detection** and **Spam Threshold** |
| [[Excluded addresses\|v2-Privacy#excluding-addresses]] | **Excluded IP Addresses** |

### Older Data

Reports show no data for months older than **Keep reporting data (months)** on [[Data Retention|v2-Data-Retention]].

## Roles and Permissions

| To | Who |
|---|---|
| Open a report, including the Ecommerce reports | Anyone who can view reports on the Property |
| See the details of a cube build from **Data as of** | Administrators |

The roles are on [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

- A report is of a Property, across all of its Observation Profiles. A 1.x report was of one site.
- Several [[1.x periods|v2-Changes-from-1.x]] are gone.
