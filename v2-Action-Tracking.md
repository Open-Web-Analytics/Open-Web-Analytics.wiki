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

It sends `trackCustomEvent( action_name, … )`:

| Argument | Sent as | Stored in |
|---|---|---|
| `action_group` | `eps_action_group` | `params.action_group` |
| `action_name` | The event name | `event_type` |
| `action_label` | `eps_action_label` | `params.action_label` |
| `numeric_value` | `epn_numeric_value`, when it is a number | `params.numeric_value` |

**The action name is not reshaped.** A 1.x name such as `Recipe Print`, with a space, is not a legal event name, so the tracker sends nothing for it. Change such names to event names, such as `recipe_print`.

## Actions migrated from 1.x

The upgrade turns each 1.x action into a custom event, renamed to an event name: `Signup Form Submit` becomes `signup_form_submit`. Its group, label and value are stored as `params.group`, `params.label` and `params.value`. See [[Upgrading from 1.x|Upgrading-from-1.x#actions]].

These are not the names `trackAction` sends:

| | Migrated from 1.x | Sent by `trackAction` in 2.0 |
|---|---|---|
| Event name | The 1.x name, lowercased, other characters turned to underscores | The name as passed; refused if it is not an event name |
| Group | `group` | `action_group` |
| Label | `label` | `action_label` |
| Value | `value` | `numeric_value` |

To report migrated and new actions together, send the migrated names with `trackCustomEvent`: `eps_group`, `eps_label` and `epn_value`, under the migrated event name.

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
| A beacon of type `track.action`, from a 1.x tracker or the PHP SDK's `trackAction()` | Refused: `track.action` is not a legal event name |
