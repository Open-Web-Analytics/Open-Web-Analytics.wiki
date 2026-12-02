A custom event is an event your site names itself, for something a visitor does that OWA does not record on its own, such as opening a size guide or signing up for a newsletter.

## Sending a Custom Event

Your pages send one with the tracker's `trackCustomEvent` command, a name and its properties:

```javascript
owa_cmds.push( [ 'trackCustomEvent', 'newsletter_signup', { eps_form: 'footer' } ] );
```

The command is on [[Javascript Tracker|Javascript-Tracker#trackcustomevent]], the names the tracker accepts on [[Event Properties|Event-Properties#custom-events]], the property prefixes (`eps_` for text, `epn_` for numbers) on [[Event Properties|Event-Properties#custom-properties]], and sending one from PHP on [[Sending Events|Sending-Events]]. Names are compared without regard to case: `newsletter_signup` and `Newsletter_Signup` are counted as one event.

## The Events Report

**Visitors → Events** lists every event recorded on the Property, built-in and custom, by **Event Name**, with its count and the sessions and users that sent it. The chart above the table shows each event over time.

![The Events report, with the store's custom events among the built-in ones](images/v2/custom-events/events-report.png)

| To see | Use |
|---|---|
| Events by one of their properties | Register the property as a [[custom dimension\|Custom-Dimensions]], then use it in the Events report's table or a [[custom report\|Custom-Reports]] |
| An event as a conversion | A [[goal event definition\|Goals]] triggered by the event, chosen under **Custom events** in its event picker. It needs no conditions |
| The steps leading to an event | A [[funnel\|Custom-Reports#funnel-editor]] whose last step is the event |

## Roles and Permissions

| To | Who |
|---|---|
| See custom events in reports | Anyone who can view reports on the Property |
| Make a custom event a goal | [[Administrators\|Goals#roles-and-permissions]] |

The roles are on [[User Permissions|User-Permissions]].

## Changes from 1.x

1.x recorded these as **actions**, with a name, group, label and numeric value, in their own reports. In 2.0 an action is a custom event.

| 1.x | 2.0 |
|---|---|
| Action name | The event name, lowercased, each run of other characters made one underscore (`Recipe Print` → `recipe_print`), cut to 40 characters. A name that would not start with a letter, starts `owa_`, or is the name of a built-in event gets `action_` in front |
| Action group, label and numeric value | The properties `group`, `label` and `value` |
| **Action Tracking** and **Action Groups** reports | The **Events** report |
| `trackAction` | `trackCustomEvent`. A `trackAction` call from an old tag or the PHP SDK is stored as a custom event, named as above |

The upgrade [[migrates 1.x actions|Upgrading-from-1.x#actions]] by the same rule. To report new events together with migrated ones, use the same name and send `eps_group`, `eps_label` and `epn_value`.
