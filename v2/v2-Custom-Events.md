> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Action Tracking|Action-Tracking]].

A custom event is an event you name yourself, for something a visitor does that OWA does not record on its own, such as printing a recipe. It is stored and reported like any built-in event.

## Sending a custom event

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
| The name | A letter, then up to 39 letters, digits and underscores. Not the name of a built-in event and not starting `owa_`, in any case: `Purchase` and `OWA_test` are refused too. The tracker sends nothing for any other name. See [[Event Properties\|v2-Event-Properties#custom-events]] |
| `eps_` properties | Text |
| `epn_` properties | Numbers. A value that is not a number is dropped at ingest |
| How many | Up to 25 custom properties per event |

Names are compared without regard to case: `recipe_print` and `Recipe_Print` are counted as one event. Use one spelling.

The event is stored in `owa_event_raw` with its name in `event_type` and its properties in `params`, without their prefixes.

To send custom events from PHP, see [[Sending Events|v2-Sending-Events]].

## Reporting on custom events

| To see | Use |
|---|---|
| How often each event happened, and the sessions and users | The **Events** report, which lists every event by **Event Name** |
| Events by one of their properties | Register the property as a [[custom dimension\|v2-Custom-Dimensions]] on the Property, then use it in a custom report |
| An event as a conversion | A goal event definition triggered by the event. It needs no conditions. See [[Goals\|v2-Goals]] |
| The steps leading to an event | A funnel whose last step is the event. See [[Reports\|v2-Reports#funnels]] |

## Changes from 1.x

1.x recorded these as **actions**, with a name, group, label and numeric value, in their own table and reports. 2.0 has no action type: an action is a custom event.

| 1.x | 2.0 |
|---|---|
| Action name | The event name, lowercased, each run of other characters made one underscore (`Recipe Print` → `recipe_print`), cut to 40 characters. A name that would not start with a letter, starts `owa_`, or is the name of a built-in event gets `action_` in front |
| Action group, label and numeric value | The properties `group`, `label` and `value` |
| **Action Tracking** and **Action Groups** reports | The **Events** report |
| `trackAction` | `trackCustomEvent`. A `trackAction` call from an old tag or the PHP SDK is stored as the custom event above |

The upgrade migrates 1.x actions by the same rule; see [[Upgrading from 1.x|Upgrading-from-1.x#actions]]. To report new events together with migrated ones, use the same name and send `eps_group`, `eps_label` and `epn_value`.
