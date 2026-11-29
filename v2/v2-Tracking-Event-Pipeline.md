> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Tracking Event Pipeline|Tracking-Event-Pipeline]].

This page follows one tracking request from the browser to the rows it becomes in `owa_event_raw`, and on to the reporting cube. The tables are described on [[Data Model|v2-Data-Model]], and every property on [[Event Properties|v2-Event-Properties]].

## Overview

| Stage | Where | What happens |
|---|---|---|
| 1. Send | The tracker or the PHP SDK | A request to `log.php` carrying one event |
| 2. Answer | `log.php` | The response is sent and closed before OWA loads |
| 3. Request | `log.php` | The request's parameters become an event. Only parameters a request may set are kept |
| 4. Edge | `CoreAPI::logEvent()` | The event is named, stamped with what the server saw, and checked. It is ingested now or queued |
| 5. Queue | The tracker-ingest queue | Optional. A queued event is ingested by the `drain-tracker-ingest` job |
| 6. Property | `base.processRequest` | Values are cleaned to their declared types, and derived properties are worked out |
| 7. Store | `EventRawHandlers` | The spam score, the extra events, then one transaction writes the rows and the visitor store |
| 8. Build | The `rebuild-cube` job | The Property's reporting cube is built from the new rows |

## 1. Send

The [[Javascript Tracker|v2-Javascript-Tracker]] sends each event as one request, under short wire keys such as `e_t` (event name), `site`, `v_id` and `s_id`. Other clients may send the same keys, or the long property names with or without the `owa_` prefix. See [[Sending Events|v2-Sending-Events]].

## 2. Answer

`log.php` answers first: a 1×1 GIF to a `GET`, a redirect to `blank.php` to a `POST`. It ends the response with `fastcgi_finish_request()` (or LiteSpeed's equivalent, else a flush), then loads OWA and ingests the event. The client is never told whether the event was stored.

`log.php` runs on servers whose [[role|v2-Server-Roles]] is `full` or `collector`. The `disabledEndpoints` and `disableAllEndpoints` settings turn it off: it still answers, and ingests nothing.

## 3. Request

1. Each parameter is read under its own name, with or without the `owa_` prefix. A beacon with `_v` 2 or later is URL-decoded once, by PHP, so a title or property holding `%25` is stored with it. A beacon with no `_v`, such as the PHP SDK's, is decoded a second time.
2. The event name is `e_t`, else `event_type`.
3. The parameters are filtered against an allowlist. Kept: a property some event declares, under its wire key or its long name; an older spelling OWA translates; and a custom property under `eps_`, `epn_`, `vps_` or `vpn_` with a legal name. Everything else is dropped. A property the server derives, such as `ip_address` or `revenue`, cannot be set by a request.

The URLs of a beacon with `_v` 2 or later (`page_location`, `HTTP_REFERER`, `target_url`, `form_destination`) are stored with the path percent-decoded once and the scheme, host and query as the browser sent them, and without the fragment (stage 6): `/caf%C3%A9/a%20b?q=a%20b` is stored as `/café/a b?q=a%20b`. In the path, `%3F`, `%23`, a control character and a byte that is not part of a valid UTF-8 character stay encoded. `page_path` follows the path; `page_query`, `referer_query` and the campaign tags are read from the query as sent. Titles and every other value are stored as the page had them.

## 4. Edge

In order:

| Step | What happens |
|---|---|
| Older names | `base.page_request`, `dom.click` and `ecommerce.transaction` become `page_view`, `click` and `purchase`. Older property spellings, and the tracker's short wire keys, become the long names |
| Event name check | The name must be a built-in event, a module's event, or a legal custom event name. `session_start` and `first_visit` are refused. The server creates them at stage 7. A name that differs from a built-in or module event's only in case, such as `Purchase`, is refused. Any other name is dropped |
| The edge stamp | The IP address, user agent, language, request headers for spam scoring, and `ts`, the time of receipt in microseconds. Later stages cannot read the request |
| Excluded IPs | A request from an address in **Excluded IP Addresses** (`excluded_ips`) is dropped |
| Unknown site | An event whose site id the install does not have is dropped |

The event is then queued, if the server queues, or ingested at once.

## 5. Queue

A server queues every event when `OWA_QUEUE_TRACKING_EVENTS` is `true`, its role is `collector`, or a schema update is pending. The `drain-tracker-ingest` job ingests the queue every minute, from stage 6. When an event ingested at once fails to be written, it is queued and retried. See [[Server Roles|v2-Server-Roles#the-tracking-queue]] and [[Scheduled Jobs|v2-Scheduled-Jobs]].

A queued event keeps the edge stamp from stage 4. Its `ts` is the time it arrived.

When the `full` server ingests a queued event, it applies the Profile's IP settings first, because a collector has no database to read them from and queues the address unmasked. An event whose address is in the Profile's **Excluded IP Addresses** is dropped. Then the address is masked when the Profile's **Anonymize IP Addresses** is on.

## 6. Property

The event goes to the processor registered for its name: `base.processRequest` for every built-in event and every custom event. A module may register its own: the Domstream module's `domstream` events go to its own processor and tables, and none of the stages below apply to them.

`base.processRequest`:

1. Cleans each property to its declared type (integer, string, URL, JSON, boolean). A value its type refuses is removed: text for an integer, such as `49,17`, or a list for a one-value property. Properties no module declares are cleaned as text.
2. Splits custom variables (`cv1` to `cv5`, as `name=value`) into named values.
3. Works out the derived properties: browser, operating system and device from the user agent; location from the IP address; `host`, `page_path` and `page_query` from the page URL; `referer_host`; the landing page's campaign tags (`tagged_*`); the visitor's previous non-direct visit (`prior_touch_*`) from the visitor store; `revenue` in minor units; and `yyyymmdd` from `ts`.
4. From every URL it stores (`page_location`, `HTTP_REFERER`, `target_url`, `form_destination`), removes the fragment, the **URL Parameters** (`query_string_filters`), `owa_overlay` and `owa_state`, and cuts it to 1024 characters.
5. Passes the event through the `post_processed_tracking_event` filter, then dispatches it as `tracking.<event name>`.

## 7. Store

`EventRawHandlers` listens for every `tracking.*` event.

1. **Spam score.** The request is scored against the spam rules. One whose score reaches the **Spam Threshold** writes nothing, and is counted in `owa_spam_block`. See [[Spam Detection|v2-Spam-Detection]].
2. **The set of events.** The incoming event is handed to the `tracking_events_pre_save` filter as a list. OWA's callbacks, by priority:

   | Priority | Callback | Adds or removes |
   |---|---|---|
   | 10 | `MaterializedEvents` | Adds `session_start` when the event carries `is_new_session_start`, and `first_visit` when it carries `is_new_visitor_created` |
   | 50 | `PurchaseDeduplication` | Removes a `purchase` whose transaction id the Profile already has, compared case-sensitively |
   | 100 | `GoalMarking` | Adds a goal event for each goal event definition an event in the set meets. See [[Goals\|v2-Goals]] |

3. **Rows.** Each event becomes a row. An event with no site id, visitor id, session id or time is dropped, with a notice in the error log: `v2 ingest: dropping an event, it carries no visitor id.` An integer its column cannot hold, such as a `scroll_depth` of 200, is stored as NULL.
4. **Already stored?** A row's id is derived from its site, visitor, session, time, name and sequence number. A beacon delivered twice derives the same ids. When the first row's id is already in `owa_event_raw`, nothing is written.
5. **One transaction** writes every row, and the visitor store (`owa_visitor_acquisition`): the visitor's acquisition, from the landing of their first session (the beacon that raises `first_visit`); the user properties (`vps_`, `vpn_`); and the visitor's last non-direct visit, from a session's landing event with tags or a referrer. If any write fails, none is kept, and the event is queued to retry.
6. **After the commit**:
   - a row for a day before yesterday queues a `cube-rebuild` job for that day and Property, five minutes later. The routine build covers only yesterday and today;
   - `base.new_session`, `base.new_visitor` and `base.new_page_view` are announced to listeners.

## 8. Build

The `rebuild-cube` job runs every five minutes and builds each Property's reporting cube from `owa_event_raw`. Reports read the cube. An event appears in them after the next build. **Realtime** reads `owa_event_raw` directly. See [[Reporting Cubes|v2-Reporting-Cubes]].

Source, medium, campaign, channel and attribution are worked out in the build. A corrected rule reaches past days when they are rebuilt. See [[Channels and Attribution|v2-Channels-and-Attribution]].

## Filter points

A module can change an event at each stage through these filters. See [[Filters|v2-Filters]].

| Filter | Stage | Value passed |
|---|---|---|
| `ingest.request.pre` | Request | The decoded parameters, before the allowlist |
| `ingest.request.post` | Request | The event, before `logEvent()` |
| `ingest.edge.pre` | Edge | The event, before the edge stamp |
| `ingest.edge.post` | Edge | The event, stamped and checked, before it is queued or processed |
| `ingest.property.pre` | Property | The event, before any property is worked out |
| `ingest.property.post` | Property | The event, every property worked out |
| `post_processed_tracking_event` | Property | The event, before it is dispatched |
| `tracking_events_pre_save` | Store | The list of events the beacon will be stored as |

A callback on `tracking_events_pre_save` must decide from the events and the site's configuration only. A retried beacon runs it again and must produce the same set.

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| Handlers wrote fact and dimension rows to a table per event type | One handler writes every event to `owa_event_raw` |
| Sessions were rows, updated as page views arrived | A session is an id on each event. `session_start` is a row added beside the event that starts one |
| `base.first_page_request`, `base.page_request_logged`, `base.session_update` and `base.feed_request` | Not raised. `base.new_session`, `base.new_visitor` and `base.new_page_view` are announced after a beacon is stored |
| An optional event queue drained by `processEventQueue`, and a retry queue in `owa_queue_item` | The tracker-ingest queue, drained every minute by the scheduler |
| Robots dropped by user agent | A spam score for every request |
| — | A cached 1.x tag's beacons are read: its event names are translated at the edge, and its values are decoded a second time, as 1.x did |
