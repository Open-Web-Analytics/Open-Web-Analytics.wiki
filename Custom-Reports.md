Besides the reports OWA [[ships|Reports]], you can build your own: pick what to
measure, what to break it down by, and how to draw it. A custom report behaves
like any other — same URL form, same period controls, same site selector.

## Building one

1. Open **Custom Reports** from the reporting interface.
2. **New report.** Give it a name — that is what appears in the list and at the
   top of the report.
3. **Add a widget** and choose its type. The type decides what you are asked for
   next, so choose it first — see [[Report Widgets|Report-Widgets]] for what each
   one can and cannot do.
4. For each widget, choose its **metrics** (what is counted) and its
   **dimensions** (what it is broken down by). Which combinations are allowed
   depends on the metric — see [[Metrics & Dimensions|Metrics-&-Dimensions]].
5. **Save.** The report appears in the list and can be opened like any other.

A report must say what it measures before it can be saved. A widget with no
metric is not a widget yet, and saving is refused rather than storing something
that cannot be drawn.

## Limits

| | |
|---|---|
| Widgets per report | 10 |
| Metrics per widget | 4 |
| Dimensions per widget | 4 |

The per-widget limits are further constrained by type — a pie or a table card
takes exactly one of each. See [[Report Widgets|Report-Widgets]].

## Who can see and edit one

| Action | Capability |
|---|---|
| See the list of custom reports | `view_site_list` |
| Create, edit or delete one | `edit_reports` |

**Editing is narrower than viewing.** A custom report can be edited by the person
who created it, or by someone who may see every report. Anyone who can open
reports at all can *read* one.

Deleting a report removes the report, not the data — every custom report is a
saved question, and the underlying events are untouched.

See [[User Permissions|User-Permissions]].

## Opening one

The same URL form as any other report:

```
index.php?do=base.report&reportId=<id>&siteId=<your site id>
```

## Through the REST API

Custom reports are readable through the API like any other report. See
[[REST API|REST-API]].

## Custom reports and report definitions

The two are the same model reached two ways.

- **Custom reports** are rows, built through the interface, owned by the person
  who made them, and specific to one installation.
- **[[Report definitions|Report-Definitions]]** are JSON files shipped by a
  module, the same for every installation that has the module.

A custom report is validated against the same rules a shipped definition is, so
what you can build in the interface and what a module can ship are deliberately
the same set of things.

## See also

[[Report Widgets|Report-Widgets]] · [[Reports]] ·
[[Report Definitions|Report-Definitions]] ·
[[Metrics & Dimensions|Metrics-&-Dimensions]] · [[User Permissions|User-Permissions]]
