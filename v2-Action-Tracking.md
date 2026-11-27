> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Action Tracking|Action-Tracking]].

An action is something a visitor does that is not a page view: printing a recipe, playing a video, opening a chat. 1.x stored actions as their own kind of row, with a name, a group, a label and a value. 2.0 has no separate action type. An action is a **custom event**: the action's name is the event name, and anything else about it is a custom property of the event.

## Sending an action

Send it with `trackCustomEvent`, a name and its properties:

```javascript
owa_cmds.push( [ 'trackCustomEvent', 'recipe_print', {
    eps_group: 'cooking',
    eps_label: 'Italian Chicken Soup',
    epn_value: 1
} ] );
```

| Part | Rule |
|---|---|
| The name | A letter, then up to 39 letters, digits and underscores. Not one of OWA's own event names, and not starting `owa_`. The tracker sends nothing for any other name. See [[Event Properties\|v2-Event-Properties#custom-events]] |
| `eps_` properties | Text |
| `epn_` properties | Numbers. A value that is not a number is dropped at ingest |
| How many | Up to 25 custom properties per event |

Keep one spelling per action: `event_type` compares without regard to case, so `recipe_print` and `Recipe_Print` are counted as one event. The event is stored in `owa_event_raw` with its name in `event_type`, and its properties in `params`, without their prefixes.

From PHP, the OWA PHP SDK sends an action with `trackAction()`. See [[Ways to Send Events|v2-Invocation#the-owa-php-sdk]].

## trackAction

`trackAction`, the 1.x command, still works and is deprecated:

```javascript
owa_cmds.push( [ 'trackAction', 'cooking', 'recipe_print', 'Italian Chicken Soup', 1 ] );
```

The tracker sends it as 1.x did, as an event of type `track.action`, and so do a cached 1.x tag and the PHP SDK's `trackAction()`. On ingest, OWA turns it into the same custom event the upgrade makes from a 1.x action:

| 1.x argument | Stored as |
|---|---|
| `action_name` | The event name, in `event_type`: lowercased, each run of other characters one underscore, such as `Recipe Print` → `recipe_print`. A name that would not start with a letter, starts `owa_`, or is an event OWA collects gets `action_` in front. Cut to 40 characters |
| `action_name`, when that changed it | `params.action_name`, as sent |
| `action_group` | `params.group` |
| `action_label` | `params.label` |
| `numeric_value` | `params.value`, when it is a number |

A name with no letter or digit in it leaves no event name, and the event is refused.

## Actions migrated from 1.x

The upgrade turns each 1.x action into a custom event by the same rule, so an action sent with `trackAction` and its migrated history are one event, with the same properties. See [[Upgrading from 1.x|Upgrading-from-1.x#actions]].

To send a new action with `trackCustomEvent` that reports together with these, use the same name and `eps_group`, `eps_label` and `epn_value`.

## Reporting on actions

| To see | Use |
|---|---|
| How often each action happened, and the sessions and users | The **Events** report, which lists every event by **Event Name** |
| Actions by group, label or value | Register the property as a [[custom dimension\|v2-Custom-Dimensions]] on the Property, such as `group`, then use it in a custom report |
| An action as a conversion | A goal event definition triggered by the action's event. It needs no conditions. See [[Goals\|v2-Goals]] |
| The steps leading to an action | A funnel whose last step is the action's event. See [[Reports\|v2-Reports#funnels]] |

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| A `track.action` event, stored in `owa_action_fact` | A custom event named for the action, in `owa_event_raw` |
| Action group, label and numeric value | Custom properties, reportable once registered as custom dimensions |
| **Action Tracking** and **Action Groups** reports | The **Events** report |
| A beacon of type `track.action`, from a 1.x tracker or the PHP SDK's `trackAction()` | Stored as the custom event the upgrade makes from a 1.x action. See [trackAction](#trackaction) |
