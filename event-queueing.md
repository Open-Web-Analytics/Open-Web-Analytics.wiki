## Activating Event Queuing

To activate event queuing define the OWA_QUEUE_EVENTS constant in your owa-config.php file like so:

`define('OWA_QUEUE_EVENTS', true);`

## Incoming Tracking Event Queue

New tracking events recorded by log.php will be written to an events.txt file in the owa-data/logs/ directory.

### Queue Types

The Incoming Tracking Event Queue implementation is plug-able. There are currently two implementations for this event queue: `file` (which is the default) and `http`. The file implementation is a simple log file, while the http implementation will post the event to a remote OWA instance that has been setup as a remote queing endpoint (see below).

### Remote (http) Event Queuing

It is sometimes preferable to offload the logging of events to a different server in order to avoid slowing down the main user initiated php process. When Remote Event Queuing is enabled, your OWA logging instance will send its pre-processed tracking events to another instance of OWA that has been setup as a Remote Queuing Endpoint.

To enable remote http event queuing you must activate the "Remote Queue" module via the Admin > Settings > Modules screen and specify the URL of the endpoint in your owa-config.php file like so:

`$this->setSetting( 'remoteQueue', 'endpoint', 'http://domain/path/to/owa/queue.php');`

### Setting up a Remote Queue Endpoint Instance

The queue.php endpoint is disabled by default and must be activated if you want an OWA instance to act as a remote event queue. This can be done be explicitly resetting the disabled endpoints in remote instance's config file:

`$this->setSetting( 'disabledEndpoints', []);`

NOTE: Even though it's possible, it's not a good idea to queue over the public Internet. Remote queuing endpoints should be secured on a private subnet and only made accessible to the logging instances within your network. 

Next, you must explicitly set the event types that you want your remote event queue to process. This can be done in your config file like so:

`$this->setSetting( 'allowed_queued_event_types', ['base.page_request', ...]);`

These steps will be simplified by a module in a future release.

## The Processing Queue

OWA uses a second event queue called "processing" for persisting secondary events that need to be retried at a later time. This queue is typically used in cases where there are multiple OWA logging instances setup to write to the same database. In this case it is likely that tracking events for a single user session could be recorded across multiple servers and processed out of order. OWA event processing assumes eventual consistency and the Processing queue is used to store out of order events so they can be retried at a later date.

# Processing the Event Queues

The event queue can be processed by invoking OWA's comand line interface like so:

` /path/to/php5 cli.php cmd=processEventQueue`

You will want to use cron to call this as often as you need to in order to avoid the event queue getting too large. See Event processing for more details. 