A report is made of **widgets**. Each widget is one question drawn one way, and
the type you pick decides what it is allowed to ask — how many metrics, how many
dimensions, whether a reader can regroup it, and how much of the row it takes.

Pick the type first. The rest of the builder changes to suit it.

## The types

| Type | What it is | Width |
|---|---|---|
| **Table** (`grid`) | A full-width table. Several metrics and dimensions, and the reader can regroup and filter it. | full row |
| **Table card** (`grid-card`) | A narrow table of one metric by one dimension. No controls; its rows can link to the report that details them. | quarter row |
| **Pie** (`pie`) | Share of one metric across the values of one dimension. | quarter row |
| **Trend** (`trend`) | One metric over time, as a chart. Always by date. | half row |
| **Trend card** (`trend-card`) | A half-width version: its totals sit above the chart, it cannot be broken out by a dimension, and it names its own metrics. | half row |
| **Metric boxes** (`metric-boxes`) | Totals for the period, one box per metric. | — |

## What each type can and cannot do

| | metrics | dimensions | reader controls | links out |
|---|---|---|---|---|
| `grid` | up to 4 | up to 4 | **yes** — regroup and filter | no |
| `grid-card` | **exactly 1** | **exactly 1** | no | **yes** |
| `pie` | **exactly 1** | **exactly 1** | no | no |
| `trend` | up to 4 | date **+ 1** of your choosing | no | no |
| `trend-card` | up to 4 (its own) | date **only** | no | no |
| `metric-boxes` | up to 4 | none needed | no | no |

A report may hold up to **10 widgets**.

### Why the table types are two things

A table and its controls are one decision, not two.

A **Table** is an *explorer*. It can carry several metrics and dimensions and it
draws the bar that lets a reader regroup and filter — which needs room, because
every control adds a column. So it is always full width.

A **Table card** is a *reading*. One metric against one dimension, a quarter of
the row, no controls. It is the type whose rows can **link** to the report that
details them, which is how a summary page leads into a detail one.

### Why a trend is always by date

A trend is a metric **over time** — that is what makes it a trend rather than a
chart of something else — so its first grouping is always a date. What a reader
sees is day or month, chosen at the chart; the definition stores the default.

A `trend` may carry **one** more dimension, and that one is yours: its values
become the lines, so *visits by medium* is a line per medium over the filled
total.

That second dimension **cannot be another measure of time** — `date`, `day`,
`month`, `year`, `dayofweek`, `dayofyear`, `weekofyear`. A trend of visits by
month, plotted over months, is not a chart anyone meant to ask for.

### Why a trend card cannot be broken out at all

A trend card is a headline figure with the shape behind it, at half a row. There
is no space for a legend of six lines and no grid beneath it to say what they
are. A card that could be broken out would be a trend that had been made too
small to read.

It also **names its own metrics** rather than inheriting the report's, so two
cards side by side can show different things.

## Visualizations

A **visualization** is a different kind of report — one the builder asks
different questions for, because it is not a metric by a dimension at all.

| Kind | What it answers |
|---|---|
| **Funnel** | How many people reached each step of a path, in order, and where they left. |

A funnel asks for a path rather than metrics and dimensions, so it is built on
its own screen. See [[Conversion Tracking|Conversion-Tracking]].

## See also

[[Custom Reports|Custom-Reports]] · [[Reports]] ·
[[Report Definitions|Report-Definitions]] — the same widgets, as JSON ·
[[Metrics & Dimensions|Metrics-&-Dimensions]]
