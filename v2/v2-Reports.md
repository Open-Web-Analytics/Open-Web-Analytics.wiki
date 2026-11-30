> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Reports|Reports]].

A report shows one Property's data for the date range in its header, across every Observation Profile of the Property. To see one Profile on its own, filter or group by the **Profile Name** dimension (see [[Metrics and Dimensions|v2-Metrics-and-Dimensions]]). How to build your own reports and funnels is on [[Custom Reports|v2-Custom-Reports]].

## The Report Screen

![The Dashboard: the navigation, the Property chooser, the date range and the cards](images/v2/reports/dashboard.png)

| Control | What it does |
|---|---|
| The rail | Down the left edge: a section for each group of reports, then **Custom Reports**, and **Settings** at the foot. Hover over a section to see its reports without leaving the page |
| The column | Beside the rail: the reports of the current section. **Overview** opens the section's own report. **Dashboard**, **Realtime** and **Goals** are single reports and have no column. The chevron at its top hides it, and your browser remembers the choice |
| The Property chooser | In the header, beside the logo: the Organization, the current Property and its domain. Open it to list every Property you can see. Administrators also see **edit** beside each name, which opens its settings, and **add new**, which creates a Property. Choosing a Property opens its **Dashboard** |
| The date range | At the right of the report's title. See [Choosing the date range](#choosing-the-date-range) |
| **Data as of** | Under the title. See ["Data as of"](#data-as-of) |
| The menu button | On a narrow screen, in the header: opens the navigation and the Property chooser |

Until the Property's reporting cube is first built, a report shows a notice in place of its data. See [[Reporting Cubes|v2-Reporting-Cubes]].

## Choosing the Date Range

The date range button shows the current period. Select it to open the panel.

![The date range panel: the periods on the left, the dates and the calendar on the right](images/v2/reports/period-picker.png)

| Control | What it does |
|---|---|
| A period under **Relative** | A period counted from today, such as **Last 7 days**. Its dates show under **Date range** and cannot be typed over |
| **Custom date range** | Under **Fixed**. Type the **Start date** and **End date**, or select a start day and then an end day on the calendar |
| **Compare** | Adds a second range, chosen in the list under it: **Previous period**, **Previous period (same weekdays)**, **Previous year**, **Previous year (same weekdays)** or **Custom date range**. Its dates show under **Compared to**. The report then shows each figure's change from that range |
| **Cancel**, **Apply** | Close the panel, or show the report for the dates in it |

On a phone the panel opens as a sheet from the bottom of the screen, with the periods as buttons.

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

Days are calendar days in the installation's timezone. A report opened without a period shows **Last 7 days**, unless an administrator sets another default; see [[Settings|v2-Settings]]. When the range is a single day, trend charts are drawn by hour.

### "Data as of"

When the range includes today or yesterday, the header shows **Data as of** and the time the Property's cube was last built. New events appear in reports after the next build. A warning follows when the scheduled build is not running or the last build stopped on this Property's cube; administrators see a **details** link to the cube's status. See [[Reporting Cubes|v2-Reporting-Cubes]].

## Overview Reports

**Dashboard** and the **Overview** of each section are made of cards:

| Card | Shows |
|---|---|
| Trend | The period's totals for a few metrics, above a chart of one of them |
| Table card | One metric by one dimension, ten rows, each with a bar against the largest; the bar with a chevron under the rows shows more of them. Above the rows: what it counts and any filter of its own, such as **Sessions by Source, where Medium is referral**, and the total over every row. **Full report** at its foot opens the report it summarizes |
| Share chart | Each value of one dimension as its share of one metric: the five largest, and the rest summed as **Other** |
| Table | A full table, such as **Most Recent Visits** on the Dashboard. See [The table](#the-table) |

**View Full Report**, beside a card's title, opens the report it summarizes. The card types are on [[Report Widgets|v2-Report-Widgets]].

## Detail Reports

Most other reports show a trend chart, a box per metric under it, and a full-width table.

![The Channels report: the metric set tabs, the trend chart and its boxes, and the table](images/v2/reports/detail-report.png)

| Control | What it does |
|---|---|
| Tabs above the chart | On a report measured by the Property's metric sets (below): one tab per set |
| A metric box | Charts that metric, and sorts the table by it, largest first |
| **Hour**, **Day**, **Month** | Beside the chart's title: how the chart is drawn over time. **Hour** is offered for ranges of up to eight days |
| The chart's lines | One for each of the table's top five rows, in the order the table is sorted, and the total as the filled area. Hover over the chart to read each line's value on a day |

<!-- BEGIN GENERATED: report-metric-sets -->

| Tab | Shown when | Metrics |
|---|---|---|
| **Site Usage** | Always | Sessions, Engagement Rate, Pages Per Session, Average Engagement Time Per Session, Total Users |
| **Goals** | The Property has an active goal event definition | Sessions, Goal Events, Goal Value, Goal Events Per Session |
| **Ecommerce** | `enableEcommerceReporting` is on for the Property | Sessions, Transactions, Revenue, Revenue Per Session, Average Order Value, Ecommerce Conversion Rate |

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
| **Rows per page** | 10, 25, 50 or 100 |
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
| **Heatmap** | The page, in a new window, with the clicks made on it in the date range drawn over it. See [[Heatmaps and Recordings\|v2-Heatmaps-and-Recordings#heatmaps]] |
| **Element clicks** | **Dom Clicks** for the page: its clicks by the id and tag of the element clicked |
| **Recordings** | **Recordings**, filtered to the page. Offered while the Domstream module is active. See [[Heatmaps and Recordings\|v2-Heatmaps-and-Recordings#recordings]] |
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

When the database cannot count a funnel within 60 seconds, the report shows **The database could not count this funnel in time. Try a shorter period or fewer conditions.**

## Roles and Permissions

| To | Who |
|---|---|
| Open a report, including the Ecommerce reports | Anyone who can view reports on the Property |
| See the details of a cube build from **Data as of** | Administrators |
| Edit or add a Property from the Property chooser | Administrators |

The roles are on [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

- A report is of a Property, across all of its Observation Profiles. A 1.x report was of one site.
- Several 1.x periods are gone. See [[Changes from 1.x|v2-Changes-from-1.x]].
