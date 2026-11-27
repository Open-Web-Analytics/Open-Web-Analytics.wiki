> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Report Widgets|Report-Widgets]].

A report is made of widgets. Each widget draws one result set: metrics, by dimensions, over the report's date range. Its type sets how many of each it takes, how wide it is added, and whether a reader can regroup it. To build a report from them, see [[Reports|v2-Reports#building-a-report]]; for the JSON a widget is stored as, see [[Report Definitions|v2-Report-Definitions#widgets]].

## Types

The types the report editor offers:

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

A [[report definition|v2-Report-Definitions#types]] in a module can also use `report-links` and `heatmap-link`, which the editor does not offer.

## Layout

A report is a grid of 12 columns. **Third**, **Half**, **Two thirds** and **Full** are 4, 6, 8 and 12 of them; **Short** and **Tall** are one and two rows. Widgets fill the rows in their order in the **Layout**.

A **Table** is always full width. A widget saved without a width is drawn at 3 columns for a table card, 6 for a trend card, and full width for the rest.

## Table

A full-width table the reader can explore: sort by a column, change or add a dimension, filter, and page through, as described on [[Reports|v2-Reports#the-table]]. The reader's changes are not saved.

Above its rows is the **Total** for the period. A report with a trend chart and a table draws a line on the chart for each of the table's top rows.

## Table card

A narrow table of one metric by one dimension, ten rows, with no controls.

**Rows link to** is offered on a table card only: each row opens a report about that value. The editor lists the reports that are about one value of the card's dimension, such as **Page Detail** for **Page Path**.

## Full report link

A widget grouped by a dimension can carry a **Full report link**, with its own **Link text**, to a report that groups by the same dimension and needs no parameter, such as **Pages** for a widget grouped by **Page Path**. On a table card the link sits at the foot; on another widget, beside its heading, or at its foot when it has none.

## Share chart

Each value of one dimension as its share of one metric, ranked: the five largest each get a bar, and the rest are summed into **Other**. Stored as type `pie`.

## Trend chart

One metric over time, with a box under the chart for each of the widget's metrics. Its first dimension is always **Date**. The reader can switch the chart between **Hour**, **Day** and **Month**; **Hour** is offered for periods of up to eight days. A trend over a single day is drawn by hour.

A second dimension breaks the chart out: the six largest values each get a line, the total of every value stays as the filled area, and a table of the values, 25 to a page, is drawn under the boxes. The second dimension cannot be a time dimension, such as **Month** or **Day of Week**; see the **Time** group on [[Metrics and Dimensions|v2-Metrics-and-Dimensions#time]].

The chart plots the first of the widget's metrics.

## Trend card

A half-width trend: the period's totals for its metrics sit above a line chart of one of them. It cannot be broken out by a dimension. It charts the first of its metrics.

## Info boxes

The period's totals, one box per metric, with no dimensions. An info box widget with one metric and no heading shows its name inside the box.

## Funnels

A funnel is built from steps rather than widgets. It counts how many people reached each step of a path, in order, and where they left. See [[Reports|v2-Reports#funnels]].

## What a widget must satisfy

A custom report is checked when it is saved and each time it is opened. A widget is refused, with the message shown in the editor, when it breaks one of these:

| Rule | Message |
|---|---|
| A known type | `Widget <n> has an unknown widget type "…". Types: …` |
| Metrics and dimensions that exist, including the Property's [[custom dimensions\|v2-Custom-Dimensions]] | `Widget <n> names "…", which is not a known metric.` (or `dimension`) |
| At least one metric | `Widget <n> names no metrics.` |
| At most six metrics; at most four dimensions, eight on a **Table** | `Widget <n> names 7 metrics; the most is 6.` |
| A table card or share chart has exactly one metric and one dimension | `Widget <n> is a Share chart, which draws one metric. This one names 2 metrics.` |
| A trend is over **Date** first | `Widget <n> is a Trend chart, which is always over date; this one starts with "…".` |
| A trend adds at most one dimension, a trend card none | `Widget <n> is a Trend chart: one metric over date and at most one more dimension. This one names 2 more.`, or `Widget <n> is a Trend card: one metric over date and no other dimension. This one names 1 more.` |
| A trend is not broken out by time | `Widget <n> cannot be broken out by "…": time is already its axis.` |
| A chart's metric is one of the widget's metrics | `Widget <n> charts …, which it does not measure. Its metrics: ….` |
| Rows link to a registered report about the row's dimension | `Widget <n> links to report "…", which is not registered.` |
| The full report link goes to a registered report that shows something this widget shows | `Widget <n> has a full-report link to "…", which shows nothing this widget shows.` |
| Sorts on a metric or dimension | `Widget <n> sorts on "…", which is not a metric or a dimension.` |
| Filters that name a metric or dimension, with an operator and a value | The constraint's own message |

A report saved before an upgrade can break a rule it met when it was made, for example by naming a dimension that was since renamed. It is listed with **Can't be drawn**, and opening it shows `This saved report cannot be drawn: … Edit the report to fix it.`

See also [[Custom Reports|v2-Custom-Reports]] · [[Reports|v2-Reports]] · [[Report Definitions|v2-Report-Definitions]] · [[Metrics and Dimensions|v2-Metrics-and-Dimensions]]
