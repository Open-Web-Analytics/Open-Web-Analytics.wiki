> **This page documents OWA 1.x. It has been superseded by the 2.0 documentation: see [[Tracking Event Pipeline|Tracking-Event-Pipeline]].**

This page describes the life cycle of tracking events from origination by client applications to persistence in OWA's storage engine.

## Pipeline Stages

1. **Origination** — A tracking event is created by a client. This is most commonly the [[Javascript Tracker|v1-Javascript-Tracker]], but events can also originate from the [OWA PHP SDK](https://github.com/Open-Web-Analytics/owa-php-sdk) or any client that posts to the REST logging interface.

2. **Transport** — The event is sent to OWA's logging endpoint, `log.php`, as a set of `owa_`-prefixed name/value pairs (over an image beacon, `fetch`/`XHR`, or a direct server-side request).

3. **Event construction** — `log.php` assembles the request parameters into an `owa_event` object with an event type (e.g. `base.page_request`, `dom.click`, `ecommerce.transaction`) and a message payload. The server — not the client — is authoritative for the event timestamp.

4. **Dispatch** — The event is handed to OWA's event dispatcher, which uses an observer pattern to notify every [[event handler|v1-Event-Handlers]] registered for that event type. See [[Event Types|v1-Event-Types]] for the list of events fired during tracking.

5. **Handling** — Handlers perform the analytic work for the event: resolving dimensions, generating derived identifiers, and building the fact/dimension rows that will be written to the database. A single event may be processed by more than one handler, and handlers may in turn generate new (second-order) events that re-enter the pipeline.

6. **Persistence / Queuing** — By default, handlers write their results to the database synchronously within the same PHP process. When [[Event Queueing|v1-Event-Queueing]] is enabled, incoming events are instead written to an intermediate queue and persisted later by a separate `processEventQueue` process, so the tracking request can return without waiting on database writes.

7. **Storage** — Processed events are persisted into OWA's [[Database Schema|v1-Database-Schema]] — a star schema of fact tables surrounded by related dimension tables — where they become available to the reporting interface and the [[Data Access API|v1-Data-Access-API]].

## Related Documentation

- [[Event Types|v1-Event-Types]] — the events fired at each stage of tracking.
- [[Event Handlers|v1-Event-Handlers]] — how handlers listen for and process events.
- [[Event Queueing|v1-Event-Queueing]] — asynchronous processing of the pipeline.
- [[Deployment|v1-Deployment]] — distributing recording, queuing, and processing across servers.
