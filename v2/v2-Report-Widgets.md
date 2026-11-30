> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Report Widgets|Report-Widgets]].

A report is made of widgets. Each widget draws metrics, by dimensions, over the report's date range. You add them to a custom report in the [[report editor|v2-Custom-Reports#report-editor]]. A funnel has no widgets; see [[Reports|v2-Reports#funnels]].

![A custom report: info boxes, a trend chart of sessions, a share chart of channels and a table card of landing pages](images/v2/report-widgets/report.png)

<!-- BEGIN GENERATED: report-widgets -->

| Widget type | What it draws | Metrics | Dimensions | Width when added |
|---|---|---|---|---|
| **Table** (`grid`) | A full-width table. Several metrics and dimensions, and the reader can regroup and filter it. | Up to 6 | Up to 8 | Full, always |
| **Table card** (`grid-card`) | A narrow table of one metric by one dimension. No controls; its rows can link to the report that details them. | 1 | 1 | Half |
| **Share chart** (`pie`) | Each value of one dimension as its share of one metric, ranked, with the rest as Other. | 1 | 1 | Half |
| **Trend chart** (`trend`) | One metric over time as a chart, with a box per metric under it. Always by date; a dimension added to it draws a line per value. | Up to 6 | Date, plus up to 1 more | Full |
| **Trend card** (`trend-card`) | A half-width trend chart: its totals sit above the chart, it cannot be broken out by a dimension, and it names its own metrics. | Up to 6 | Date only | Half |
| **Info boxes** (`metric-boxes`) | Totals for the period, one box per metric. | Up to 6 | None | Full |

A report holds up to 10 widgets. Widths are **Third**, **Half**, **Two thirds** and **Full**; heights are **Short** and **Tall**.

<!-- END GENERATED: report-widgets -->

A widget can link to the full report it summarizes: **View Full Report** beside its name, or **Full report** at the foot of a table card.

## Info Boxes

The period's totals, one box per metric.

![Info boxes: sessions, users, page views and engagement rate](images/v2/report-widgets/info-boxes.png)

An info box widget with one metric and no name shows the metric's name inside the box. When the report is compared with another range, each box shows the change.

## Trend Chart

One metric over time, with a box under the chart for each of the widget's metrics.

![A trend chart of sessions, with a box for sessions and one for users](images/v2/report-widgets/trend-chart.png)

| Control | What it does |
|---|---|
| A box under the chart | Charts that metric. The chart starts on the widget's first metric |
| **Hour**, **Day**, **Month** | How the chart is drawn over time. **Hour** is offered for ranges of up to eight days. A range of one day is drawn by hour |
| Hover over the chart | Shows the value of each line on that day |

A trend chart broken out by a dimension (**Break out by** in the editor) draws a line for each of the six largest values, the total of every value as the filled area, and a table of the values under the boxes, 25 to a page. A time dimension, such as **Month** or **Day of Week**, cannot break out a trend; see the **Time** group on [[Metrics and Dimensions|v2-Metrics-and-Dimensions#time]].

In a report with a trend chart and a [table](#table), the chart draws a line for each of the table's top five rows, in the order the table is sorted, and selecting a box also sorts the table by that metric, largest first.

## Trend Card

A half-width trend: the period's totals for its metrics above a line chart of the first of them. It cannot be broken out by a dimension.

![A trend card of blog page views](images/v2/report-widgets/trend-card.png)

## Share Chart

Each value of one dimension as its share of one metric, largest first: the five largest each get a bar, and the rest are summed into **Other**.

![A share chart of sessions by channel](images/v2/report-widgets/share-chart.png)

## Table Card

A narrow table of one metric by one dimension: ten rows, each with a bar against the largest. Above the rows are what it counts, with any filter of its own, such as **Sessions by Source, where Medium is referral**, and the total over every row.

![A table card of sessions by landing page](images/v2/report-widgets/table-card.png)

| Control | What it does |
|---|---|
| The bar with a chevron under the rows | Shows more rows, until the card holds them all |
| A row | Opens a report about that value, when the card's **Rows link to** is set in the editor, such as **Page Detail** for a page |
| **Full report** | At the card's foot: opens the report the card summarizes |

## Table

A full-width table of up to six metrics and eight dimensions. The reader can sort, regroup, filter and page through it; see [[Reports|v2-Reports#the-table]].

![A table of sessions and page views by landing page, for newsletter visits](images/v2/report-widgets/table.png)

## Roles and Permissions

| To | Who |
|---|---|
| See the widgets of a report | Anyone who can view reports on the Property |
| Add, change and remove a custom report's widgets | Those who can build custom reports. See [[Custom Reports\|v2-Custom-Reports#roles-and-permissions]] |
