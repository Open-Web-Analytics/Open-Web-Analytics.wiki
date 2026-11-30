> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Conversion Tracking|Conversion-Tracking]].

A goal is something you want visitors to do: reach a confirmation page, sign up, buy. You describe one as a **goal event definition** on a Property. Each event that meets the definition adds a **goal event**, named after the definition, which reports count like any other event.

## Goal Event Definitions

The list of a Property's definitions is on **Settings → Property → Goal event definitions**.

![The goal event definitions of a Property: two active and one inactive](images/v2/goals/list.png)

| Column or control | What it shows or does |
|---|---|
| **Name** | The name its goal events are stored under |
| **Counts** | The event and its conditions, such as **page_view where page_path Exactly matching /checkout/thank-you**. A definition on a custom event with no conditions reads **every** *event*. One on a built-in event with no conditions reads **no condition set — counts nothing** |
| **How often**, **Value**, **Status** | As set in the form |
| **Edit** | Opens the form |
| **Add New Goal Event Definition** | Opens an empty form |

## The Goal Event Definition Form

![A new goal event definition named Basket_Viewed: a page_view where Page path is exactly matching /cart](images/v2/goals/editor.png)

| Control | What it does |
|---|---|
| **Name** | The event name its goal events are stored under, such as `Signup_Completed`. Letters, digits and underscores. **It cannot be changed once saved** |
| **Counts when** | A sentence: **A** *event* **event where** **all** or **any** **of these match:**, then the conditions. The event button opens the [event chooser](#the-event-that-counts) |
| [A condition](#conditions) | A **Property**, a **Comparison** and a **Value** |
| **+**, **X** | Add another condition, or remove this one |
| **Value** | Optional. [What one goal event is worth](#value), in the Property's currency |
| **How often** | **Once per event** adds a goal event for every event that matches. **Once per session** adds one for the first match in a session, and none for the rest of it. A new definition starts as **Once per event** |
| **Status** | **Active** or **Inactive**. An inactive definition is kept and stops counting |
| **Save Goal Event Definition** | Saves the definition. The form refuses one that could never count, and says why next to the field |
| **Delete Goal Event Definition** | On a saved definition. Asks first. It stops counting and leaves the list; its goal events stay in reports |

To rename a goal, create a definition with the new name and switch the old one to **Inactive**.

### The Event That Counts

The event button opens the [[field chooser|v2-Reports#the-field-chooser]] on two groups:

| Group | Offers |
|---|---|
| **Built-in events** | Such as `page_view`, `click`, `form_submit`, `file_download`, `purchase`, `session_start` and `first_visit`, each with what it is. `exception` cannot trigger a goal |
| **Custom events** | The custom events the Property's sites sent in the last 90 days, most frequent first, up to 100. **Another custom event…** shows a field beside the button to type any other name |

A definition on a built-in event needs at least one condition. A definition on a [[custom event|v2-Custom-Events]] needs none: every one of those events is a goal event. The names a custom event can have are on [[Event Properties|v2-Event-Properties#custom-events]].

### Conditions

The **Property** of a condition is chosen in the field chooser, which offers only what the chosen event carries: a `page_view` has no click target, so **Target URL** is not offered for it. Custom properties and [[custom dimensions|v2-Custom-Dimensions]] are not offered.

A condition compares the value as OWA stores it:

| Property | Stored as |
|---|---|
| **Page path** | The path alone, without the query string, the trailing slash or an index page such as `index.html`: `/thanks`, not `https://www.example.com/thanks/` |
| **Page URL** | The full URL, query string included |
| **Revenue**, **Tax**, **Shipping** | Minor units of the currency: `5998` for 59.98 USD |
| **Source (from the URL)**, **Medium (from the URL)**, **Campaign (from the URL)** | The landing URL's tags, on the events of the beacon that started the session only |

| Comparison | Matches when the property… |
|---|---|
| **Exactly matching** | is the value |
| **Not matching** | is anything other than the value |
| **Contains** | contains the value |
| **Begins with** | starts with the value |
| **Matches regex** | matches the value as a regular expression |
| **Greater than**, **Less than** | is a number greater or less than the value. A value that is not a number does not match |

- A property the event does not carry matches nothing under any comparison, **Not matching** included: "Medium is not `email`" does not match an event with no medium.
- **Matches regex** takes a pattern without delimiters. It ignores case and matches anywhere in the value: `/thanks` also matches `/shop/thanks/2`. Anchor it with `^` and `$` to match the whole value. The limits on a pattern are on [[Metrics and Dimensions|v2-Metrics-and-Dimensions#regular-expressions]].

## Value

| The definition | The goal event's value |
|---|---|
| Has a value | That value, in the Property's **Currency** |
| Has no value, and a `purchase` met it | The purchase's revenue, in the purchase's currency |
| Has no value, and any other event met it | None |

The **Goal Value** metric adds up the values.

## When Goal Events Are Made

Goal events are made as each event arrives, from the definitions active at that moment.

- A new definition does not mark events recorded before it was saved.
- A change to a definition applies to events that arrive after the save.
- An event that meets two definitions adds two goal events, one under each name.
- A new goal event is in reports after the [[next build of the Property's cube|v2-Reports#data-as-of]].

## Goal Events in Reports

![The Goals report: goal events by day, and each goal by channel](images/v2/goals/report.png)

| Where | What it shows |
|---|---|
| **Goals** report | Goal events, goal value and goal events per session by day, and each goal's count and value by attributed channel |
| **Model Comparison** report | Goal events and goal value by the channel that first acquired the user, beside the channel credited by the last touch |
| The **Goals** tab | On [[reports measured by the Property's metric sets\|v2-Reports#detail-reports]], once the Property has an active definition |
| **Goal Event** dimension | Whether a row is a goal event. Filter a custom report by it |
| **Event Name** dimension | The definition's name, on a goal event |
| **Engaged Sessions** | A session with a goal event is engaged, unless `session_start` or `first_visit` met the goal |

The goal metrics (**Goal Events**, **Goal Value**, **Goal Events Per Session**, **Goal Events Per User**) are on [[Metrics and Dimensions|v2-Metrics-and-Dimensions#goals]]. The steps that lead to a goal are a [[funnel|v2-Custom-Reports#funnel-editor]].

## Things to Keep in Mind

### Once per Event or Once per Session

A visitor who opens the thank-you page three times in one session adds:

| How often | Goal events |
|---|---|
| **Once per event** | 3 |
| **Once per session** | 1, and 1 more in each later session that opens it |

**Once per session** counts each definition on its own: a session can have one goal event of each name. A purchase OWA drops as a [[repeat of an order it already has|v2-Ecommerce-Tracking#what-your-site-must-send]] adds no goal event.

### Goal Events Are Events

A goal event is an event of its own, beside the event that met the definition. It adds to **Events** and **Events Per Session**, and has a row of its own in a table grouped by **Event Name**.

### No Goal Conversion Rate

**Goal Events Per Session** divides the goal events by every session, so with **Once per event** it can be more than 1. To count the sessions that reached a goal, [[filter a table|v2-Reports#the-table]] on **Goal Event** **Is** **Yes**: its **Sessions** are then the sessions with a goal event. Add a filter on **Event Name** to count one goal.

### Goal Value in Other Currencies

A value taken from a purchase is in the purchase's currency. **Goal Value** adds it as **Revenue** adds amounts in other currencies: [[as reported, or converted|v2-Ecommerce-Tracking#currency]] by the Currency Conversion module.

### The Goals Tab

The **Goals** tab of a detail report is shown while the Property has an active definition. Once every definition is inactive or deleted, the tab goes; the earlier goal events stay in the **Goals** report and in custom reports.

## Roles and Permissions

| To | Who |
|---|---|
| See, create, edit and delete goal event definitions | Administrators |
| See goal events in reports | Anyone who can view reports on the Property |

The roles are on [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| A goal on a Profile, numbered 1 to 15 | A goal event definition on a Property, named. It counts in every Profile of the Property |
| The `goal1Completions` to `goal15Value` metrics and the `numGoals` setting | Removed. See [Goal events in reports](#goal-events-in-reports) |
| A goal completion recorded on the session | A goal event of its own |
| Counted once per session | **Once per session** or **Once per event** |
| Goal groups and start conditions | Removed |
| A funnel names the goal it ends at, and a step can be a goal | A funnel is a custom report whose steps are events with conditions |

The [[upgrade converts 1.x goals|Upgrading-from-1.x#goals]] and renames those whose names are not event names.
