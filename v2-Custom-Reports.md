> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Custom Reports|Custom-Reports]].

A custom report is a report built on screen from the same widgets OWA's own reports use. A funnel is built and listed the same way. Each belongs to the Property it was built on, and shows that Property's data for the date range in the header.

How to build one is on [[Reports|v2-Reports#building-a-report]] and [[Reports|v2-Reports#funnels]]; what each widget draws is on [[Report Widgets|v2-Report-Widgets]].

## Opening one

A custom report's id is `custom-` followed by its number:

```
index.php?owa_do=base.report&owa_reportId=custom-<id>&owa_propertyId=<property id>
```

| The link names | Opens |
|---|---|
| The report's own Property, or a Profile of it | The report |
| No Property | The report, on its own Property |
| Another Property | **The page could not be found.** (404) |

A report or funnel the reader may not open is answered the same way as one that does not exist.

## Who can do what

| To | Needs |
|---|---|
| See the **Custom Reports** list | `view_site_list`, which every signed-in role has |
| Open a report | `view_reports` on a Profile of its Property, and one of: being its author, `edit_users`, or the report being shared |
| Build a report or funnel | `edit_reports`, and `view_reports` on a Profile of the Property |
| Edit or delete one | `edit_reports`, and being its author or having `edit_users` |
| Star one as a favorite | `view_reports`, on a report the reader may open |

By default only the `admin` role has `edit_reports`, and an `admin` has `edit_users`. The author and `edit_users` rules apply when an install gives `edit_reports` to another role through the `capabilities` setting; see [[Reports|v2-Reports#capabilities]].

Saving an edit does not change the report's author, even when an administrator saves it.

## Sharing

**Shared in everyone's list**, in the editor, is off for a new report. A shared report is listed for, and opens for, everyone who can view reports on its Property, with a **Shared** tag beside its title. Turning sharing off closes it to them again, links already sent included.

A shared report can still be edited only by its author or a user with `edit_users`.

## The list

**Custom Reports** in the rail lists the chosen Property's reports and funnels, at most 500. Its column lists **All reports**, then up to ten of the reader's favorites by name.

| Control | | URL parameter |
|---|---|---|
| **All** | Every report the reader may open: all of them for a user with `edit_users`, else their own and the shared ones | — |
| **Just mine** | Those the reader created, for an administrator too | `rosterMine=1` |
| **Favorites** | Those the reader has starred | `rosterFavorites=1` |
| Column headings | Sort by **Report**, **Type**, **Created by** or **Last updated**. Newest first by default | `rosterSort=name`, `type`, `author` or `updated`; `rosterDesc=1` or `0` |
| **New** | **Report** or **Funnel**. Shown with `edit_reports` | — |

The sort and filter are kept in the URL, so a link to the list carries them.

**Can't be drawn** marks a report that no longer passes the checks below; hover over it for the reason.

## Your version of a shipped report

The pencil beside the title of a shipped report opens the editor on it. Saving keeps **your version**, which is drawn in that report's place, at the same address and from the same navigation entry, for you on that Property. Other users, and your other Properties, still see the report as it ships.

| | |
|---|---|
| Who | `edit_reports` on the report's Property, as for building a report |
| Title | The shipped report's. It cannot be edited |
| Which reports | A shipped report the editor could have made: one that takes no value from the URL, and names its metrics. Not the 17 that draw the Property's metric sets as tabs (Browsers, Channels, Sources, Campaigns and the like), nor a drill-down such as the clicks on one page |
| What the title says | **Edited**; **Edited; the default has changed since**, after a release changed the shipped report; or **Your edited version is not drawn here: …** when it no longer passes the checks below on this Property, and the shipped report is drawn |
| Reset | **Reset to default** in the editor deletes your version: **This report is back to its default.** |
| Saved | **Your version of this report is saved.** The report opens |

Your version is not on the **Custom Reports** list, has no **Shared** switch, and keeps the shipped report's description and filter (Clicks counts only clicks).

## What a saved report must satisfy

A report is checked when it is saved, each time it is opened, and each time the list is drawn. The rules are those of a [[report definition|v2-Report-Definitions#what-the-loader-refuses]], and also:

| Rule | Message |
|---|---|
| A name, and a definition | `A custom report needs a name and at least one widget.` |
| One to ten widgets | `A report needs at least one widget.`, `A report has at most 10 widgets; this one has 11.` |
| Each widget's rules | See [[Report Widgets\|v2-Report-Widgets#what-a-widget-must-satisfy]] |
| Every metric and dimension resolves for the report's Property, its [[custom dimensions\|v2-Custom-Dimensions]] included | `Widget 2 names "…", which is not a known dimension.` |
| Its `settings` hold only `constraints`, the filter every widget applies, by dimensions that resolve and reading no URL value | `A saved report's settings take only constraints; this one has …` |

The report's name is its title. A **Table** is always saved at full width.

A saved report that no longer passes opens as `This saved report cannot be drawn: … Edit the report to fix it.` A report grouped by a custom dimension draws only on a Property where that dimension is applied.

## Saving and deleting

| | Message |
|---|---|
| A new report saved | **Custom report created.** The report opens |
| An edit saved | **Custom report saved.** The report opens |
| Deleted, from **Delete this report** in the editor | **Custom report deleted.** The list opens |
| A delete refused: someone else's report, one of another Property, or one already gone | **The custom report could not be deleted.** |

Deleting a report removes it from everyone's favorites. The event data it read is not touched.

## Where they are stored

Reports and funnels are rows of `owa_custom_report`:

| Column | Holds |
|---|---|
| `name` | The report's name |
| `user_id` | The author |
| `property_id` | The Property |
| `report_type` | `report`, or `visualization` for a funnel |
| `is_shared` | Whether it is shared |
| `definition` | The definition as JSON; a report's is in the [[report definition\|v2-Report-Definitions]] format |
| `replaces`, `replaces_hash` | For your version of a shipped report: the report's id, and the SHA-256 of the shipped definition it was made from |

There is no REST route for custom reports. Each widget's data is an ordinary result set from `GET base/v1/reports`; see [[Data Access API|v2-Data-Access-API]].

See also [[Reports|v2-Reports]] · [[Report Widgets|v2-Report-Widgets]] · [[Report Definitions|v2-Report-Definitions]] · [[User Permissions|v2-User-Permissions]]

## Changes from 1.x

A custom report upgraded from 1.x keeps its 1.x definition in the `v1_definition` column of `owa_custom_report`. See [[Upgrading from 1.x|Upgrading-from-1.x]].
