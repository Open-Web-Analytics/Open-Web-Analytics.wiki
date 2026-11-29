> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Custom Reports|Custom-Reports]].

A custom report is a report you build yourself: the tables, charts and totals you want to see together, on one page. A funnel counts how many people reached each step of a path, in order, and where they left. Both are kept in one list, and you can share them, star them as favorites, and change them later. You can also make your own version of one of the reports OWA ships.

## Finding them

Select **Custom Reports** in the rail. The column beside it lists **All reports**, then, under **Favorites**, up to ten of the reports you have starred, by name.

A custom report belongs to the Property it was built on. The list shows the reports of the Property chosen in the header, and a report opens only on its own Property. A report shows its Property's data for the date range chosen in the header. See [[Reports|v2-Reports#choosing-the-property]].

## Who can do what

| To | Who |
|---|---|
| See the list and open reports | Anyone who can view reports on the Property. They see their own reports and the shared ones. Administrators see every report |
| Star a report as a favorite | Anyone who can open it |
| Build a report or a funnel | Administrators |
| Edit or delete a report | Its author, and administrators |
| Make your own version of a shipped report | Administrators |

An installation can let other roles build reports; see [[User Permissions|v2-User-Permissions]]. A user of such a role edits and deletes only the reports they built. An administrator who edits someone else's report does not become its author.

## The Custom Reports list

![The Custom Reports list, with three favorites starred](images/v2/custom-reports/list.png)

| Control | What it does |
|---|---|
| **All**, **Just mine**, **Favorites** | Which reports to list: every report you can open, the ones you built, or the ones you starred. The number of reports listed is beside them |
| Star | Adds the report to your favorites, or removes it |
| Report name | Opens the report |
| **Report**, **Type**, **Created by**, **Last updated** | Sort by that column. Select the same heading again to reverse the order. The list opens sorted by **Last updated**, newest first |
| **New** | Makes a report or a funnel. Shown to those who can build reports |

Favorites are listed first. The list holds at most 500 reports. **Type** is **Report** or **Funnel**. **Created by** says **you** for your own reports.

| Tag beside a name | Means |
|---|---|
| **Shared** | The report is in everyone's list. See [Sharing](#sharing) |
| **Can't be drawn** | The report names something that no longer exists, such as a dimension from a module that was turned off. Hover over the tag for the reason, and edit the report to fix it |

| When the list is empty | It says |
|---|---|
| You can build reports, and there are none | **No custom reports yet. Make one.** |
| You cannot build reports, and none are shared | **No custom reports have been shared with you yet.** |
| **Just mine** is selected | **No reports of your own.** |
| **Favorites** is selected | **No favorites yet. Star a report to add it here.** |

## Making a report or a funnel

Select **New**. OWA asks **What do you want to make?**

![The New menu: Report or Funnel](images/v2/custom-reports/new-menu.png)

| Choice | Opens |
|---|---|
| **Report** | The [report editor](#the-report-editor): tables, trends and totals laid out on a grid |
| **Funnel** | The [funnel editor](#funnels) |

## The report editor

A new report opens empty.

![The report editor for a new report, with nothing in it yet](images/v2/custom-reports/editor-empty.png)

| Control | What it does |
|---|---|
| **Report name** | The report's title. Required |
| **Shared in everyone's list** | Off for a new report. See [Sharing](#sharing) |
| **Cancel** | Leaves without saving: back to the report, or to the list for a new one |
| **Save report** | Saves the report and opens it. Turned off until the report can be saved, with the reason under it |
| **Layout** | The report's widgets, as cards, in the order and at the width they are drawn. Above it, how many widgets the report has of the 10 it can hold |
| **Add a widget** | Asks what kind of widget to add. Not shown once the report has 10 |

| Under **Save report** | Means |
|---|---|
| **Add at least one widget before saving.** | The report is empty |
| **Give the report a name before saving.** | **Report name** is empty |
| **Sources has no metrics.** | The widget named has no metric chosen |

### Adding a widget

**Add a widget** shows the widget types. Choose one and its settings open.

![Choosing a widget type](images/v2/custom-reports/editor-add-widget.png)

| Type | What it draws |
|---|---|
| **Table** | A full-width table of several metrics and dimensions. The reader can regroup and filter it |
| **Table card** | A narrow table of one metric by one dimension. Its rows can link to the report that details them |
| **Share chart** | Each value of one dimension as its share of one metric, ranked, with the rest as Other |
| **Trend chart** | One metric over time as a chart, with a box per metric under it. A dimension added to it draws a line per value |
| **Trend card** | A half-width trend chart with its totals above it |
| **Info boxes** | Totals for the period, one box per metric |

What each type draws, and how many metrics and dimensions it takes, is on [[Report Widgets|v2-Report-Widgets]].

### Widget settings

The settings open in a panel beside the layout. The card being edited is marked in the layout.

![The settings of a table card, with a filter on Page path](images/v2/custom-reports/editor-widget-settings.png)

| Control | What it does |
|---|---|
| The type, and **change** | Shows the widget types again. Settings the new type cannot use are dropped; **Cancel** puts the old type back |
| **Name** | The widget's heading. Left empty, it is **Widget 1**, **Widget 2** and so on |
| **Width** | **Third**, **Half**, **Two thirds** or **Full**. A **Table** is always full width, and the panel says so in place of this control |
| **Height** | **Short** or **Tall** |
| **Metrics**, or **Metric** | **+ Add metric** opens the [[field chooser\|v2-Reports#the-field-chooser]]; each metric picked shows as a chip with an **×** to remove it. At the type's limit, **+ Add metric** is turned off. On a trend, the first metric is the one charted |
| **Dimensions**, or **Dimension** | **+ Add dimension**, as for metrics. Each dimension is another column of a table. A **Trend chart** is always over time, and this field is **Break out by**: optional, and each value of the dimension becomes its own line. A **Trend card** and **Info boxes** have no dimensions to choose |
| **Sort** | Which column orders the rows, and **Highest first** or **Lowest first** (**A to Z** or **Z to A** for a dimension). A new widget is sorted by its first metric, highest first. Not shown for trends and info boxes |
| **Filters** | **Filter** opens a form: pick a field, a condition and a value, then **Add filter**. Each filter shows as a pill with an **×**. A row must match every filter. The conditions are those of a report's table; see [[Reports\|v2-Reports#the-table]] |
| **Rows link to** | On a **Table card** whose dimension has a report about each value, such as a page: the report each row opens. **Nothing — rows are not links** is the default |
| **Full report link** and **Link text** | Where a dimension has a full report, such as Pages: a link to it, shown beside the widget's name or at the foot of a card. The text is **View Full Report »** unless you change it |
| **Cancel** | Closes the panel without changing the widget. A widget just added is removed |
| **Apply** | Puts the settings on the widget. Turned off while the widget is missing something, with the reason above the buttons: **Choose a metric.**, **Choose at least one metric.** or **Choose a dimension.** |

### The layout

![The layout with two widgets](images/v2/custom-reports/editor-layout.png)

Each card shows the widget's type, its name, what it shows (for example **Page Views by Page Title · filtered: Page Path contains /tents**), and its width and height. A card with no metrics yet is marked.

| On a card | What it does |
|---|---|
| Handle, at the top left | Drag the card onto another to move it there, or focus the handle and use the arrow keys |
| Pencil | Opens the widget's settings |
| **×** | Removes the widget |

Widgets fill the report's rows in the order of the layout, left to right.

### Saving

**Save report** saves the report and opens it, with **Custom report created.** for a new report or **Custom report saved.** for an edit.

## A saved report

![A saved custom report](images/v2/custom-reports/report.png)

![The star, the pencil and the Shared tag beside a report's title](images/v2/custom-reports/report-title.png)

| Beside the title | What it does |
|---|---|
| Star | Adds the report to your favorites, or removes it. Filled when it is one of yours |
| Pencil (**Edit report**, or **Edit visualization** on a funnel) | Opens the editor. Shown to the report's author and to administrators |
| **Shared** | The report is in everyone's list |

The period picker in the header sets the date range for every widget. A **Table** widget has the controls of a report's table; see [[Reports|v2-Reports#reading-a-report]].

A report that no longer draws opens as **This saved report cannot be drawn:** with the reason, then **Edit the report to fix it.**

## Sharing

**Shared in everyone's list**, at the top of the editor, decides who can open the report.

![The top of the editor, with Shared in everyone's list turned on](images/v2/custom-reports/editor-sharing.png)

| Switch | Who sees it in their list and can open it |
|---|---|
| Off | You and administrators |
| On | Everyone who can view reports on the Property |

Turning sharing off closes the report to the others again, including from links you already sent them. Sharing a report does not let others edit it.

## Favorites

A favorite is yours alone: starring a report changes nothing for anyone else. You can star any report you can open, including someone else's shared one.

| Where | |
|---|---|
| The star on the list, or beside a report's title | Stars or unstars the report |
| **Favorites** in the list | Lists only your favorites |
| The rail's column | Lists up to ten of your favorites, by name |

Favorites are listed first in **All** and **Just mine**. Deleting a report removes it from everyone's favorites.

## Editing and deleting

The pencil beside a report's title opens it in the editor, as it was saved.

![The editor on a saved report](images/v2/custom-reports/editor-saved.png)

**Delete this report**, at the foot of the editor, asks first.

![Delete this report? This is final.](images/v2/custom-reports/delete-confirm.png)

| | Message |
|---|---|
| **Delete report** | **Custom report deleted.** The list opens |
| The report was not deleted: it is someone else's, or it is already gone | **The custom report could not be deleted.** |

A deleted report cannot be brought back. The data it showed is not touched.

| The editor says | Means |
|---|---|
| **That report no longer exists.** | It was deleted |
| **That report belongs to somebody else. You can view it, but not change it.** | Only its author and administrators can edit it |
| **That report cannot be edited.** | A shipped report that has no editable version; see [below](#your-version-of-a-shipped-report) |

## Funnels

The funnel editor builds a funnel from its steps, and counts them as you go.

![The funnel editor with four steps and the Preview](images/v2/custom-reports/funnel-editor.png)

| Control | What it does |
|---|---|
| **Funnel name** | The funnel's title. Required |
| **Shared in everyone's list** | As for a report; see [Sharing](#sharing) |
| **Steps** | The path, first to last, up to ten steps. Each step is an event, picked in the field chooser, and optionally conditions on what the event carries: **all** or **any** of them must match. A new step is a page view, with a **Page path** condition. A step with no conditions matches every event of that name |
| **Add another condition**, **Remove this condition** | Add or remove a condition of a step |
| Handle, and **×** on a step | Moves the step (drag it, or use the arrow keys), or removes it |
| **Add a step** | Adds a step at the end |
| **Filters** | As in a widget's settings. A filter applies to every step |
| **Preview** | The sessions that reached each step, in order, in the last 30 days, and the share that continued from the step before |
| **Cancel**, **Save funnel** | Leave without saving, or save and open the funnel |
| **Delete this funnel** | On a saved funnel. Asks first: **Delete this funnel?** The funnel disappears from the list; nothing it counted is removed |

**Save funnel** is turned off while a step is incomplete, with the reason under it, such as **Give the funnel a name.**, **Step 2 needs an event.** or **Add at least one step.**

How a page step's path is matched, and what the funnel report shows, are on [[Reports|v2-Reports#funnels]].

## Your version of a shipped report

You can change one of the reports OWA ships, such as the Dashboard, for yourself. Your version is drawn in its place, from the same entry in the navigation, for you, on that Property. Everyone else, and your other Properties, still see the report as it ships.

The pencil beside the report's title, **Edit your version of this report**, opens the editor on it. It is shown on the reports the editor can make. It is not shown on the reports that switch between the Property's metric sets in tabs, such as Browsers, Channels, Sources and Campaigns, nor on a report about one item, such as the clicks on one page.

![The editor on your version of the Dashboard](images/v2/custom-reports/shipped-editor.png)

The editor works as it does for a custom report, except:

- the title is the report's own and cannot be changed;
- there is no sharing switch; in its place the editor says **Your version of this report, on this Property. Others still see the default.**;
- your version keeps the report's description, and any filter the shipped report applies to all its widgets (Clicks, for example, counts only clicks).

**Save report** saves your version and opens the report: **Your version of this report is saved.**

![The Dashboard, drawn from your version, tagged Edited](images/v2/custom-reports/shipped-edited.png)

| Tag beside the title | Means |
|---|---|
| **Edited** | You are seeing your version |
| **Edited; the default has changed since** | You are seeing your version, and a release has changed the shipped report since you made it |
| **Your edited version is not drawn here:** and the reason | Your version names something this Property does not have, and the shipped report is drawn instead |

Your version is not on the **Custom Reports** list.

### Resetting it

**Reset to default**, at the foot of the editor on your version, deletes your version.

![Reset to default, at the foot of the editor](images/v2/custom-reports/shipped-reset.png)

![Reset this report to its default?](images/v2/custom-reports/reset-confirm.png)

Confirm with **Reset to default**. The report opens as it ships: **This report is back to its default.**

See also [[Reports|v2-Reports]] · [[Report Widgets|v2-Report-Widgets]] · [[User Permissions|v2-User-Permissions]] · [[Report Definitions|v2-Report-Definitions]]

## Changes from 1.x

- A custom report belongs to one Property, and is listed only on it. In 1.x every report was seen from every site.
- Reports and funnels are one list. Funnels are no longer part of a goal; their steps are events with conditions.
- Sharing, favorites and your own version of a shipped report are new.
- A 1.x custom report is converted to 2.0's metric and dimension names during the upgrade. See [[Upgrading from 1.x|Upgrading-from-1.x]].
