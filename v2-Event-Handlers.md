> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Event Handlers|Event-Handlers]].

OWA announces what happens, such as a user account created, settings saved or a tracking event arriving, by dispatching an **event** to the handlers registered for it. A module adds behaviour by registering a handler. A handler can also be registered for a filter, which changes a value rather than reacting to an event: see [[Filters|v2-Filters]].

Dispatch is synchronous: `notify()` calls each handler in turn, in the same process, and returns when the last one has.

## Registering a handler

In the module's `_registerEventHandlers()`:

```php
public function _registerEventHandlers() {

    $this->registerEventHandler( 'base.new_user_account', 'signupHandlers' );
    $this->registerEventHandler( 'base.install_settings_saved', $this, 'onSettingsSaved' );
}
```

`registerEventHandler( $event_name, $handler, $method = 'notify' )`:

| Argument | |
|---|---|
| `$event_name` | A dispatch name, a list of them, or a namespace such as `tracking.*` |
| `$handler` | An object, or the name of a class in the module's `Handler/` directory: `'signupHandlers'` is `OWA\Module\Acme\Handler\SignupHandlers` |
| `$method` | The method called. `notify` by default |

A handler is attached once per module, event and handler class, however many times the module is constructed. Handlers registered for the exact name run first, in the order registered, then those registered for a namespace the name falls under (see [Tracking events](#tracking-events)).

## The handler

```php
<?php
namespace OWA\Module\Acme\Handler;

class SignupHandlers extends \OWA\Core\Observer {

    public function notify( $event ) {

        if ( ! $event->get( 'email_address' ) ) {

            return OWA_EHS_EVENT_HANDLED;
        }

        // ...

        return OWA_EHS_EVENT_HANDLED;
    }
}
```

The method receives the event, a `\OWA\Module\Base\Classes\Event`, and returns `OWA_EHS_EVENT_HANDLED`, or `OWA_EHS_EVENT_FAILED` when it could not do its work.

| `Event` method | |
|---|---|
| `get( $name )` | A property, or `false` when the event has none |
| `set( $name, $value )` | Sets a property. Later handlers see it, and so does the code that dispatched the event |
| `getProperties()` | Every property |
| `getEventType()` | The event's name |
| `getSiteId()` | The Profile, for a tracking event |

`\OWA\Core\Observer`, which a handler need not extend, adds `handleEvent( $action )`, which runs a controller action with the event as its `event` parameter, and `sendMail( $address, $subject, $message )`, which sends a plain-text message through the configured mailer.

## What a failure does

If any handler returns `OWA_EHS_EVENT_FAILED`, `notify()` marks the event failed and returns `OWA_EHS_EVENT_FAILED`. What that means is up to the code that dispatched it:

| Event | On failure |
|---|---|
| A tracking event | The beacon goes to the tracker-ingest queue to be retried, with back-off, then to the dead-letter queue. See [[Server Roles\|v2-Server-Roles#the-tracking-queue]] |
| `base.new_session`, `base.new_visitor`, `base.new_page_view` | Nothing: they are raised after the beacon's rows are written |
| Any other | Nothing |

A handler that throws an exception stops the dispatch, and the exception reaches the code that called `notify()`.

## Events OWA dispatches

| Dispatch name | When | Properties |
|---|---|---|
| `init` | At the end of startup, on every request | none |
| `install_complete` | The install's last step, in the wizard or `cmd=install`, has created the admin user and the first Profile | `u` (the admin's `user_id`), `site_id` |
| `base.install_settings_saved` | Install-level settings were saved, once for each module whose settings changed | `module`, `keys` |
| `base.new_user_account` | An admin added a user. Base's handler mails the invitation and sets `mail_sent` to `true` | the user's `user_id`, `email_address`, `real_name`, `role`, and `temp_passkey` |
| `base.reset_password` | Someone asked for a password reset | `email_address` |
| `base.set_password` | A user set a new password from a reset link. The password is already saved; Base's handler sends the confirmation mail | `ip`, `user_id` |
| `base.new_session` | A beacon that started a session was stored | the beacon's properties |
| `base.new_visitor` | A beacon from a new visitor was stored | the beacon's properties |
| `base.new_page_view` | A page view was stored | the beacon's properties |
| `tracking.<event type>` | A tracking event, after its properties are resolved and before it is stored | every property of the event: see [[Event Properties\|v2-Event-Properties]] |

### Tracking events

A tracking event is dispatched as `tracking.` followed by the name the tracker sent: `tracking.page_view`, `tracking.purchase`, or `tracking.signup` for a site's custom event `signup`. A handler registered for `tracking.*` hears every one, including custom events, which nothing can name in advance. Base writes `owa_event_raw` this way.

Any dispatch name can be heard by namespace, at any depth: `acme.*` hears `acme.signup` and `acme.billing.paid`. A handler registered both by name and by namespace runs once.

Writes that must be in the same transaction as the event's rows are not done in a handler. They are callbacks on the `tracking_events_pre_save` filter: see [[Filters|v2-Filters#the-events-a-beacon-is-saved-as]].

## Dispatching your own event

```php
$dispatch = \OWA\Core\CoreAPI::getEventDispatch();

$event = $dispatch->makeEvent( 'acme.signup_confirmed' );
$event->set( 'user_id', $user_id );
$event->set( 'plan', 'team' );

if ( $dispatch->notify( $event ) === OWA_EHS_EVENT_FAILED ) {
    // a handler could not do its work
}
```

Name the event `<module>.<event>`. A name nothing has registered for is dispatched to no one, and the debug log says `no listeners registered for this event type.`

## New tracking event types

A tracking event's name is data: it is stored in `owa_event_raw.event_type` and reported as the **Event Name** dimension. There are three kinds.

**A custom event.** A name the tracker sends with `trackCustomEvent`, and nothing on the server declares. It is accepted if it is a legal custom name, and stored by Base with its custom properties in `params`. Nothing needs registering. The rules for a name are on [[Event Properties|v2-Event-Properties#custom-events]].

**A module's own event.** A name a module routes to its own processor rather than to Base's, so it is stored by the module and not in `owa_event_raw`. The Domstream module does this for `domstream`, a chunk of a session recording:

```php
public function _registerEventProcessors() {

    $this->addTrackingEventProcessor( 'domstream', 'domstream.processEvent' );
}
```

with the event's properties registered in the module's constructor, so that `log.php` accepts them from a beacon:

```php
$this->registerTrackingProperties( 'regular', [
    'recording_id' => [
        'set_by'    => 'client',
        'from'      => [ 'recording_id' ],
        'events'    => [ 'domstream' ],
        'data_type' => 'string',
        'required'  => false,
        'callbacks' => [],
    ],
] );
```

The processor is a controller action, registered with `registerAction()`, that receives the event as its `event` parameter. An exact name outranks `tracking.*`, so Base's processor never sees the event and it is not dispatched to Base's handlers. The processor does the checks Base's would, such as the spam score (`\OWA\Module\Base\Classes\Spam\Score::admit( $event )`).

**A first-class OWA event.** One of the names OWA's own vocabulary declares, such as `page_view` or `purchase`. These are listed in `modules/Base/config/tracking_events.php`, with the description that appears on [[Event Properties|v2-Event-Properties]]. Adding one is a change to OWA itself:

1. Add the name and its description to `modules/Base/config/tracking_events.php`. `'goal_trigger' => false` stops it triggering a goal event definition; `'materialized' => true` marks one OWA creates at ingest and never accepts from a beacon.
2. Add its properties to `modules/Base/config/tracking_properties.json`, naming the event in each property's `events`.
3. Add the name to `RESERVED_EVENT_NAMES` in `modules/Base/src/tracker/Tracker.js`, so a site cannot send it as a custom event. A test holds the two lists equal.
4. Regenerate the `event-types` and `event-properties` sections of [[Event Properties|v2-Event-Properties]].

A first-class event is processed by Base and stored in `owa_event_raw` like any other.

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| `asyncNotify()`, which sent an event to the event queue | Removed. `notify()` is the only dispatch. Tracking beacons are queued by the tracker-ingest queue: see [[Server Roles\|v2-Server-Roles]] |
| `base.page_request`, `base.first_page_request`, `base.page_request_logged`, `base.session_update`, `base.feed_request`, `dom.click`, `dom.stream` | `tracking.<event type>` for each tracking event as it arrives, and `base.new_session`, `base.new_visitor` and `base.new_page_view` once it is stored. Feeds are not tracked. Clicks are `tracking.click`. Recordings go to the Domstream module's processor and are not dispatched |
| A failed handler's event retried from `owa_queue_item` | A failed tracking event is retried from the tracker-ingest queue. Other events are not retried |
| `owa_event` | `\OWA\Module\Base\Classes\Event`. The old name does not resolve |
