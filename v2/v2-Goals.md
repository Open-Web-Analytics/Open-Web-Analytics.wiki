> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Conversion Tracking|Conversion-Tracking]].

A goal is something you want visitors to do: reach a confirmation page, submit a form, buy. You describe one as a **goal event definition** on a Property. Each event that meets the definition adds a **goal event**: a row of its own in `owa_event_raw`, whose event name is the definition's name. Reports count goal events like any other event.

Goal event definitions match events you already collect. Your pages change only when the goal is an event your site sends itself.

## Creating a goal event definition

You need the `edit_settings` capability.

1. Choose the Property in the Property chooser, then open **Settings** > **Property** > **Goal event definitions**.
2. Select **Add New Goal Event Definition**.
3. Fill in the form (below).
4. Select **Save Goal Event Definition**.

| Field | What it does |
|---|---|
| **Name** | The event name each goal event is stored under, such as `Signup_Completed`. A letter, then up to 39 letters, digits and underscores. It must differ from the Property's other definitions, from every event OWA collects, and from the event that triggers it. **It cannot be changed once saved.** |
| **Counts when** | The event that counts, and the conditions it must meet: **A** *event* **event where** **all** / **any** **of these match:** followed by one or more conditions |
| **Value** | Optional. What one goal event is worth, in the Property's currency |
| **How often** | **Once per event** or **Once per session**. A new definition starts as **Once per event** |
| **Status** | **Active** or **Inactive**. An inactive definition is kept and stops counting |

The list on **Goal event definitions** shows each definition's name, what it counts, how often, its value and its status. A definition on a custom event with no conditions is listed as **every** *event*. One on a built-in event with no conditions is listed as **no condition set — counts nothing**.

## The event that counts

The event is the button in the sentence (**A** *page_view* **event where**…). It opens the [[field chooser|v2-Reports#the-field-chooser]] on two groups, and search covers both:

| Group | Offers |
|---|---|
| **Built-in events** | The built-in events, such as `page_view`, `click`, `form_submit`, `file_download`, `purchase`, `session_start` and `first_visit`, each with what it is. `exception` cannot trigger a goal |
| **Custom events** | The custom events the Property's sites sent in the last 90 days, most frequent first, up to 100. **Another custom event…** shows a field beside the button to type any other name |

A definition on a built-in event needs at least one condition. A definition on a custom event, sent with `trackCustomEvent`, needs none: every one of those events is a goal event. To count a signup your site reports as `newsletter_signup`, choose it and leave the conditions empty.

A custom event's name must start with a letter, have up to 40 letters, digits and underscores, and must not start with `owa_`. See [[Event Properties|v2-Event-Properties#custom-events]].

## Conditions

A condition is a **Property**, a **Comparison** and a **Value**. Add more with **+** and remove one with **X**. **all** requires every condition to match, **any** requires one.

### What a condition can test

The property is chosen in the [[field chooser|v2-Reports#the-field-chooser]], grouped like the report dimensions that read the same columns, with what each holds beside it. It offers only the properties the chosen event carries: a `page_view` has no click target, so **Target URL** is not offered for it. The properties are the columns of the event's row in `owa_event_raw`. Custom properties (`setEventProperty`, `setUserProperty`) and [[custom dimensions|v2-Custom-Dimensions]] are not offered.

A condition compares against the value as it is stored:

| Property | Stored as |
|---|---|
| **Page path** | The path alone, without the query string, the trailing slash or a directory index name such as `index.html`: `/thanks`, not `https://www.example.com/thanks/` |
| **Page URL** | The full URL, query string included |
| **Revenue**, **Tax**, **Shipping** | Minor units of the currency: `5998` for 59.98 USD |
| **Source (from the URL)**, **Medium (from the URL)**, **Campaign (from the URL)** | The landing URL's tags as collected, on the events of the beacon that started the session only |

### Comparisons

| Comparison | Matches when the property… |
|---|---|
| **Exactly matching** | is the value, exactly |
| **Not matching** | is anything other than the value |
| **Contains** | contains the value |
| **Begins with** | starts with the value |
| **Matches regex** | matches the value as a regular expression |
| **Greater than** | is a number greater than the value |
| **Less than** | is a number less than the value |

- **A property the event does not carry matches nothing**, under every comparison, **Not matching** included. "Medium is not `email`" does not match an event with no medium.
- **Matches regex** takes a pattern without delimiters. It ignores case and matches anywhere in the value, so `/thanks` also matches `/shop/thanks/2`. Anchor it with `^` and `$` to match the whole value. An `@` can be written as it is. A pattern that is not valid, or that a report filter would refuse, cannot be saved. The limits are on [[Metrics and Dimensions|v2-Metrics-and-Dimensions#regular-expressions]].
- **Greater than** and **Less than** compare numbers. A value that is not a number does not match.

The form refuses a definition it could never count, with one of these messages:

| Message | Cause |
|---|---|
| **Enter a value to compare against.** | A built-in event with no condition that has a value |
| **A** *event* **event does not carry** *property***.** | A condition on a property the chosen event does not have |
| **The regular expression is not valid.** | The pattern does not compile |
| **A goal event definition cannot have the name of the event that triggers it,** *event***.** | The name is the trigger's name |
| *Name* **is a built-in event.** | The name is the name of a built-in event |
| **Another goal event definition is called** *name***.** | The Property already has a definition with that name |

## How often a goal counts

| How often | What it adds |
|---|---|
| **Once per event** | A goal event for every event that matches |
| **Once per session** | A goal event for the first match in a session, and none for the rest of it |

An event that meets two definitions adds two goal events, one under each name. Two events of one session that arrive at the same moment can each add a goal event under **Once per session**.

A goal event records the name of the event that met it, in `goal_trigger_event_name` on `owa_event_raw`.

## Value

| The definition | The goal event's value |
|---|---|
| Has a value | That value, in the Property's **Currency** |
| Has no value, and a `purchase` met it | The purchase's revenue, in the purchase's currency |
| Has no value, and any other event met it | None |

The **Goal Value** metric adds up the values.

## When goal events are made

Goal events are made as each event arrives, from the definitions active at that moment.

- A new definition does not mark events recorded before it was saved.
- Switching a definition to **Inactive** stops it counting. Its goal events stay.
- Deleting a definition (**Delete Goal Event Definition**) stops it counting and removes it from the list. Its goal events stay in `owa_event_raw` under its name.
- Changing a definition's conditions applies to events that arrive after the save.
- To rename a goal, create a definition with the new name and switch the old one off.

## Goal events in reports

| Where | What it shows |
|---|---|
| **Goals** report | Goal events, goal value and goal events per session by day, and each goal event's count and value by attributed channel |
| **Model Comparison** report | Goal events and goal value by first channel beside the same by attributed channel |
| **Goal Event** dimension (`isGoalEvent`) | Whether a row is a goal event. Filter a custom report by it |
| **Event Name** dimension (`eventName`) | The definition's name, for a goal event |
| **Engaged Sessions** | A session with a goal event is engaged, unless `session_start` or `first_visit` met the goal |

The goal metrics (`goalEvents`, `goalValue`, `goalEventsPerSession`, `goalEventsPerUser`) are on [[Metrics and Dimensions|v2-Metrics-and-Dimensions#goals]]. A new goal event is in reports after the next cube build.

## Funnels

A funnel is not part of a goal event definition. It is a custom report of its own, whose steps are events with conditions. See [[Reports|v2-Reports#funnels]].

## How many definitions a Property can have

There is no limit.

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| A goal on a Profile, numbered 1 to 15 | A goal event definition on a Property, named. Every Profile of the Property is counted by it |
| The `goal1Completions` to `goal15Value` metrics and the `numGoals` setting | Removed. See the goal metrics under [Goal events in reports](#goal-events-in-reports) |
| A goal completion recorded on the session | A goal event: a row of its own |
| Counted once per session | **Once per session** or **Once per event** |
| Goal groups and start conditions | Removed |
| A funnel names the goal it ends at, and a step can be a goal | Funnel steps are events with conditions |

The upgrade converts 1.x goals and renames those whose names are not event names. See [[Upgrading from 1.x|Upgrading-from-1.x#goals]].
