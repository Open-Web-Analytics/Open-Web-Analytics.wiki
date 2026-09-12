In addition to the reports OWA [[ships|Reports]], you can define your own. A
custom report behaves like any other: same URL form, same period and site
controls.

## Building one

1. Open **Custom Reports** in the reporting interface.
2. Create a report and give it a name. The name appears in the list and as the
   report heading.
3. Add a widget and choose its type. The type determines what you are asked for
   next — see [[Report Widgets|Report-Widgets]].
4. Choose the widget's metrics and dimensions. Not every combination is valid;
   see [[Metrics & Dimensions|Metrics-&-Dimensions]].
5. Save.

A report cannot be saved until each widget names at least one metric.

Widget and report limits are listed in [[Report Widgets|Report-Widgets]].

## Permissions

| Action | Capability |
|---|---|
| Open a report by its URL | `view_reports` |
| See the custom report list | `view_site_list` |
| Create, edit or delete | `edit_reports` |

**Opening a report and finding it in the list are governed by different things,
and the list is the narrower of the two.**

A report reached by its URL renders for anyone with `view_reports`. That is what
makes the URL shareable, and it is safe because a custom report can show nothing
its reader could not already query for themselves.

**The list, though, shows you only the reports you created.** Holding
`view_site_list` gets you the screen; it does not get you other people's reports
on it. A user who may see everyone's — one holding `edit_users` — sees them all.
So a report can be perfectly visible to a colleague you send the link to while
being absent from their list.

Editing is narrower still: a report may be edited by the user who created it, or
by a user who may see every report. Deleting a report removes the definition
only; the underlying event data is unaffected.

There is no "shared" or "published" state. A report is either yours, or reached
by its link.

See [[User Permissions|User-Permissions]].

## Opening one

Custom reports use the same URL form as shipped reports — see [[Reports]]. They
are also readable through the [[REST API|REST-API]].

## Relationship to report definitions

Custom reports and [[report definitions|Report-Definitions]] are the same model
with different sources. A custom report is a database row created through the
interface and specific to one installation; a report definition is a JSON file
shipped by a module and present in every installation that has it. Both are
validated against the same rules.

## See also

[[Report Widgets|Report-Widgets]] · [[Reports]] ·
[[Report Definitions|Report-Definitions]] · [[User Permissions|User-Permissions]]
