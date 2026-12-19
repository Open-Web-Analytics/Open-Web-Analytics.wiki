This page lists what the [[tracker|Javascript-Tracker]] sends, what OWA adds at ingest, and [[where each value is stored|Data-Model]].

## Event types

These are the built-in events. Each has the same properties on every install.

<!-- BEGIN GENERATED: event-types -->

| Event | Description | Properties beyond those on every event |
|---|---|---|
| `click` | An element on the page was clicked, including a middle-click on a link. Sent when trackClicks is on. | `anchor_x`, `anchor_y`, `click_x`, `click_y`, `dom_element_class`, `dom_element_id`, `dom_element_name`, `dom_element_tag`, `dom_element_text`, `element_anchor`, `engagement_msec`, `goal_trigger_event_name`, `is_goal_event`, `is_outbound`, `page_height`, `page_width`, `target_host`, `target_url`, `value` |
| `exception` | An uncaught JavaScript error. Its message, source file and line number are sent in the custom properties description, source and line. Sent when trackExceptions is on, once per page view for each distinct error; the browser's ResizeObserver loop notice is not sent. | `engagement_msec`, `goal_trigger_event_name`, `is_goal_event`, `value` |
| `file_download` | A clicked link fetched a file whose extension is in the downloadExtensions option. Sent beside the click when trackClicks is on. | `dom_element_id`, `dom_element_text`, `engagement_msec`, `file_extension`, `file_name`, `goal_trigger_event_name`, `is_goal_event`, `target_host`, `target_url`, `value` |
| `first_visit` | A visitor was seen for the first time. Not sent by the tracker: OWA creates it at ingest beside the event that created the visitor. | `prior_touch_ad`, `prior_touch_campaign`, `prior_touch_medium`, `prior_touch_referer_host`, `prior_touch_source`, `prior_touch_ts`, `tagged_ad`, `tagged_campaign`, `tagged_medium`, `tagged_source`, `tagged_terms` |
| `form_start` | The visitor began filling in a form: the first change to one of its fields, or a submit with no change before it. Sent once per form per page when trackForms is on. | `engagement_msec`, `first_field_id`, `first_field_name`, `first_field_position`, `first_field_type`, `form_destination`, `form_id`, `form_length`, `form_name`, `goal_trigger_event_name`, `is_goal_event`, `value` |
| `form_submit` | A form was submitted. Sent when trackForms is on. | `engagement_msec`, `form_destination`, `form_id`, `form_length`, `form_name`, `form_submit_text`, `goal_trigger_event_name`, `is_goal_event`, `value` |
| `page_view` | A page was viewed. Sent by the trackPageView command, and again on each in-page route change when trackRouteChanges is on. | `engagement_msec`, `goal_trigger_event_name`, `is_goal_event`, `prior_touch_ad`, `prior_touch_campaign`, `prior_touch_medium`, `prior_touch_referer_host`, `prior_touch_source`, `prior_touch_ts`, `tagged_ad`, `tagged_campaign`, `tagged_medium`, `tagged_source`, `tagged_terms`, `value` |
| `purchase` | An order was completed. Sent by the trackPurchase command, which requires a transaction id, or by the older addTransaction and trackTransaction pair. | `coupon`, `ct_gateway`, `ct_line_items`, `ct_order_id`, `ct_order_source`, `ct_shipping`, `ct_tax`, `ct_total`, `ct_value`, `currency`, `engagement_msec`, `goal_trigger_event_name`, `is_goal_event`, `revenue`, `value` |
| `refund` | An order, or some of its items, was refunded. Sent by the trackRefund command, which requires the transaction id of the purchase. | `coupon`, `ct_line_items`, `ct_order_id`, `ct_shipping`, `ct_tax`, `ct_value`, `currency`, `engagement_msec`, `goal_trigger_event_name`, `is_goal_event`, `revenue`, `value` |
| `scroll` | How far down the page the visitor scrolled, at the deepest threshold reached, and only after a scroll. Sent at once on reaching the last threshold, otherwise with the engagement sent while the page is open (see user_engagement) or when the page is hidden or left; a page scrolled further afterwards sends another, deeper one. The cube marks the deepest of each page view (Deepest Scroll), which the Scroll Depth report counts. Sent when trackScroll is on; the thresholds are the scrollThresholds option (25, 50, 75 and 90 percent by default). | `engagement_msec`, `goal_trigger_event_name`, `is_goal_event`, `scroll_depth`, `value` |
| `session_start` | A session began. Not sent by the tracker: OWA creates it at ingest beside the event that started the session, usually a page_view. | `prior_touch_ad`, `prior_touch_campaign`, `prior_touch_medium`, `prior_touch_referer_host`, `prior_touch_source`, `prior_touch_ts`, `tagged_ad`, `tagged_campaign`, `tagged_medium`, `tagged_source`, `tagged_terms` |
| `user_engagement` | Time spent on the page that no other event has reported yet. Sent when the page is hidden or left, and while it stays open at 10 and 30 seconds and 1, 2 and 5 minutes of time on the page. Sent automatically; less than a second is not sent on its own. | `engagement_msec`, `goal_trigger_event_name`, `is_goal_event`, `value` |
| `view_search_results` | A site-search results page was viewed, recognised by a search term in one of the siteSearchParams query parameters (q, s, search, query and keyword by default). Sent by the trackSiteSearch command, and on each in-page route change when trackRouteChanges is on. | `engagement_msec`, `goal_trigger_event_name`, `is_goal_event`, `search_term`, `value` |

Every event carries: `HTTP_REFERER`, `HTTP_USER_AGENT`, `beacon_version`, `browser_type`, `browser_version`, `city`, `consent_state`, `content_group`, `country`, `country_code`, `device_brand`, `device_model`, `device_type`, `event_seq`, `event_type`, `fsts`, `hhmm`, `host`, `ip_address`, `is_new_session_start`, `is_new_visitor_created`, `language`, `num_prior_sessions`, `os`, `os_version`, `page_location`, `page_path`, `page_query`, `page_title`, `referer_host`, `referer_query`, `screen_resolution`, `session_id`, `site_id`, `spam_rules`, `spam_score`, `state`, `sts`, `ts`, `user_id`, `visitor_id`, `yyyymmdd`.

<!-- END GENERATED: event-types -->

### Goal events

A **goal event definition** (**Settings** > **Property** > **Goal event definitions**) names a trigger event, optional conditions, how often it counts and a value. When an event meets a definition, OWA adds a **goal event** at ingest: a row of its own, named by the definition, with `is_goal_event` = 1. The event that met it stays an ordinary row with `is_goal_event` = 0. An event that meets two definitions adds two goal events.

| How often | What it adds |
|---|---|
| **Once per event** | A goal event for every event that matches. A new definition counts this way. |
| **Once per session** | A goal event for the first match in a session, and none for the rest of it. |

A goal event's `value`, in minor units with its `currency`, is its definition's value in the Property's currency. When the definition has no value and a purchase met it, the goal event carries the purchase's revenue and currency. Otherwise it has no value. The **Goal Value** metric adds them up.

A definition is triggered by a built-in event, such as `page_view` or `click`, or by a custom event sent with `trackCustomEvent`. `exception` cannot trigger one. Conditions and naming rules are on [[Goals|Goals]].

Goal events are made when the event arrives. A definition you create today does not mark earlier events.

### Custom events

Send a custom event with `trackCustomEvent`:

```javascript
owa_cmds.push(['trackCustomEvent', 'video_play', { eps_title: 'Intro', epn_seconds: 42 }]);
```

A name starts with a letter and has up to 40 letters, digits and underscores. The tracker refuses a name in any of these cases:

<!-- BEGIN GENERATED: custom-event-names -->

| Refused when the name | Value |
|---|---|
| Does not match | `/^[A-Za-z][A-Za-z0-9_]{0,39}$/` |
| Is a built-in event | `click`, `exception`, `file_download`, `first_visit`, `form_start`, `form_submit`, `page_view`, `purchase`, `refund`, `scroll`, `session_start`, `user_engagement`, `view_search_results` |
| Is an event a tracker module sends | `domstream` (Domstream module) |
| Starts with | `owa_` |

<!-- END GENERATED: custom-event-names -->

Names are compared without regard to case: `my_event` and `My_Event` group as one event. Send one spelling. A name that differs from a built-in event's only in case, such as `Purchase` or `Page_View`, is refused by the tracker and by the server. Reports group custom events by the **Event Name** dimension like any other.

### Other events the tracker sends

| Event | Sent by | Properties |
|---|---|---|
| `exception` | `trackExceptions`, for an uncaught script error. Sent once per page view for each message, source file and line. The browser's "ResizeObserver loop" notice is not sent | `eps_description` (the message, up to 255 characters), `eps_source` (the script's URL, up to 255 characters), `epn_line` |
| `domstream` | `trackDomStream`, from the Domstream module: one event per chunk of a page interaction recording | Stored by the Domstream module in its own tables, not in `owa_event_raw` |

## Properties

<!-- BEGIN GENERATED: event-properties -->

### Sent by the tracker

| Property | Wire key | Stored in | Events | Type | Required | Description |
|---|---|---|---|---|---|---|
| `HTTP_REFERER` | `p_r` | column `referer_url` | every event | url | no | The URL of the page that referred the visitor to this page, its path decoded, on every event of the page, without the parameters named in the query_string_filters setting, owa_overlay and owa_state. Absent when the browser sent none. |
| `anchor_x` | `el_ax` | column `anchor_x` | `click` | integer | no | Where across the clicked element the click landed, in thousandths of its width. |
| `anchor_y` | `el_ay` | column `anchor_y` | `click` | integer | no | Where down the clicked element the click landed, in thousandths of its height. |
| `beacon_version` | `_v` | column `beacon_version` | every event | integer | no | The format version of the beacon the tracker sent. Absent from trackers older than versioning. |
| `click_x` | `c_x` | column `click_x` | `click` | integer | no | The horizontal position of the click, in pixels. |
| `click_y` | `c_y` | column `click_y` | `click` | integer | no | The vertical position of the click, in pixels. |
| `consent_state` | `v_cs` | column `consent_state` | every event | string | no | The consent state the page declared when the event was sent: granted or denied. Absent when the page declared nothing. |
| `content_group` | `p_cg` | column `content_group` | every event | string | no | The content group the site assigned to the page. Absent when the page has none. |
| `coupon` | `o_cpn` | `params.coupon` | `purchase`, `refund` | string | no | The coupon code applied to the whole order. |
| `ct_gateway` | `o_gw` | `params.gateway` | `purchase` | string | no | The payment gateway used for the order. |
| `ct_line_items` | `o_items` | `params.items` | `purchase`, `refund` | json | no | The order's line items, as a JSON list. |
| `ct_order_id` | `o_id` | column `transaction_id` | `purchase`, `refund` | string | no | The order's transaction id. Required on a purchase or refund. |
| `ct_order_source` | `o_src` | `params.order_source` | `purchase` | string | no | Where the order was placed, as the site describes it. |
| `ct_shipping` | `o_shp` | column `shipping` | `purchase`, `refund` | integer | no | The shipping charge on the order, sent in major units and stored in the currency's minor units. |
| `ct_tax` | `o_tax` | column `tax` | `purchase`, `refund` | integer | no | The tax on the order, sent in major units (12.50) and stored in the currency's minor units (1250). |
| `ct_total` | `o_tot` | — | `purchase` | integer | no | The order total including tax and shipping, as the older addTransaction command sends it: sent in major units (12.50) and converted to the currency's minor units (1250). Revenue is derived from it when no ct_value is sent. |
| `ct_value` | `o_val` | — | `purchase`, `refund` | integer | no | The order's value excluding tax and shipping, as trackPurchase and trackRefund send it: sent in major units and converted to the currency's minor units. |
| `currency` | `o_cur` | column `currency` | `purchase`, `refund` | string | no | The ISO 4217 code of the order's currency, on a purchase or refund. When the tracker sends none: on a refund, its purchase's currency; otherwise the Property's currency setting. On a goal event, the currency of its value. Absent on every other event. |
| `dom_element_class` | `el_cl` | `params.element_class` | `click` | string | no | The class attribute of the clicked element. Absent when it has none. |
| `dom_element_id` | `el_id` | column `element_id` | `click`, `file_download` | string | no | The id of the clicked element, or of the link containing it. Absent when it has none. |
| `dom_element_name` | `el_nm` | `params.element_name` | `click` | string | no | The name attribute of the clicked element. Absent when it has none. |
| `dom_element_tag` | `el_tg` | column `element_tag` | `click` | string | no | The HTML tag of the clicked element, such as a or button. |
| `dom_element_text` | `el_tx` | `params.element_text` | `click`, `file_download` | string | no | The text of the clicked link (a button's value, an image's alt text), with whitespace collapsed. |
| `element_anchor` | `el_a` | column `element_anchor` | `click` | string | no | The element the click landed on, as a hash of its path from the nearest ancestor with an id. |
| `engagement_msec` | `e_ems` | column `engagement_msec` | every event | integer | no | Time the visitor spent on the page since the tracker last reported it, in milliseconds. |
| `event_seq` | `e_sq` | column `event_seq` | every event | integer | no | The event's position within its session, counted by the tracker. Absent from older trackers. |
| `event_type` | `e_t` | column `event_type` | every event | string | no | The event's name: the name of a built-in event or of a custom event. |
| `file_extension` | `f_ext` | column `file_extension` | `file_download` | string | no | The extension of the downloaded file, one of the tracker's downloadExtensions. |
| `file_name` | `f_nm` | column `file_name` | `file_download` | string | no | The path of the downloaded file on its host, percent-decoded once (/docs/café.pdf). |
| `first_field_id` | `fm_ffid` | `params.first_field_id` | `form_start` | string | no | The id of the first field the visitor changed. Absent when the form was submitted without a change. |
| `first_field_name` | `fm_ffnm` | `params.first_field_name` | `form_start` | string | no | The name of the first field the visitor changed. Absent when the form was submitted without a change. |
| `first_field_position` | `fm_ffp` | `params.first_field_position` | `form_start` | integer | no | The position of the first field the visitor changed among the form's fillable fields, counting from 1. |
| `first_field_type` | `fm_fft` | `params.first_field_type` | `form_start` | string | no | The type of the first field the visitor changed, such as text, email, checkbox, select-one or textarea. |
| `form_destination` | `fm_dst` | `params.form_destination` | `form_start`, `form_submit` | url | no | The absolute URL the form submits to, its path decoded; the page itself when the form has no action. Stored as page_location is: without the parameters named in the query_string_filters setting, owa_overlay, owa_state and the fragment, at most 1024 characters. |
| `form_id` | `fm_id` | `params.form_id` | `form_start`, `form_submit` | string | no | The id of the form. Absent when it has none. |
| `form_length` | `fm_len` | `params.form_length` | `form_start`, `form_submit` | integer | no | How many fields in the form a visitor can fill in, not counting buttons and hidden inputs. |
| `form_name` | `fm_nm` | `params.form_name` | `form_start`, `form_submit` | string | no | The name of the form. Absent when it has none. |
| `form_submit_text` | `fm_stx` | `params.form_submit_text` | `form_submit` | string | no | The label of the button that submitted the form. Absent when a script submitted it. |
| `fsts` | `v_fts` | column `visitor_fsts` | every event | integer | no | When the visitor was first seen, as a Unix timestamp in seconds from the visitor's clock. |
| `is_new_session_start` | `s_new` | — | every event | boolean | yes | Set on the one event that started a new session. |
| `is_new_visitor_created` | `v_new` | — | every event | boolean | yes | Set on the one event that created a new visitor. |
| `is_outbound` | `el_lo` | column `is_outbound` | `click` | boolean | no | Whether the clicked link leads off the site, decided by the tracker. |
| `num_prior_sessions` | `v_nps` (older trackers: `nps`) | column `prior_sessions` | every event | integer | yes | How many sessions the visitor had before this one; 0 on a first visit. |
| `page_height` | `p_h` | column `page_height` | `click` | integer | no | The height of the browser window when the click happened, in pixels. |
| `page_location` | `p_l` (older trackers: `page_url`) | column `page_location` | every event | url | no | The full URL of the page, its path decoded and its query string as the tracker sent it, without the parameters named in the query_string_filters setting, owa_overlay and owa_state, and without its fragment. At most 1024 characters. |
| `page_title` | `p_t` | column `page_title` | every event | string | yes | The page's title. |
| `page_width` | `p_w` | column `page_width` | `click` | integer | no | The width of the browser window when the click happened, in pixels. |
| `screen_resolution` | `d_sr` | column `screen_resolution` | every event | string | no | The device's screen size as WIDTHxHEIGHT in CSS pixels. Dropped if it is not in that shape. |
| `scroll_depth` | `sc_d` | column `scroll_depth` | `scroll` | integer | no | The deepest scroll threshold the visitor reached on the page view, as a percentage of the page. |
| `search_term` | `p_q` | column `search_term` | `view_search_results` | string | no | The site-search term from the results page's URL. |
| `session_id` | `s_id` | column `session_id` | every event | string | no | The id of the session, created by the tracker. |
| `site_id` | `site` | column `site_id` | every event | string | no | The id of the tracked site the event belongs to. An event for a site the install does not have is refused. |
| `sts` | `s_sts` | column `session_start_ts` | every event | integer | no | When the current session started, as a Unix timestamp in seconds from the visitor's clock. |
| `target_url` | `el_lu` | column `target_url` | `click`, `file_download` | url | no | The URL of the link that was clicked, its path decoded, without port, user name, password or fragment, and without campaign parameters, OWA's own parameters and the parameters named in the query_string_filters setting. A directory index page name, such as index.html, is removed when no query string is left, and a trailing slash is removed. A URL whose scheme is not http or https is not stored. |
| `user_id` | `u_id` | column `user_id` | every event | string | no | The site's own id for a logged-in visitor. |
| `visitor_id` | `v_id` | column `visitor_id` | every event | string | no | The id of the visitor, created by the tracker and kept in its visitor cookie. |

### Read from the request

| Property | Request keys, in order | Stored in | Events | Type | Required | Description |
|---|---|---|---|---|---|---|
| `HTTP_USER_AGENT` | `HTTP_USER_AGENT` | column `raw_ua` | every event | string | yes | The browser's User-Agent header, as received. Browser, operating system and device are derived from it. |
| `ip_address` | `HTTP_X_FORWARDED_FOR`, `REMOTE_ADDR` | column `ip_address` | every event | string | yes | The visitor's IP address: reading X-Forwarded-For's hops and then the connecting address from the right, the first that is neither private nor a trusted proxy (trusted_proxies); no other header is read. Anonymized when the Profile's anonymize_ips setting is on; a collector queues it unmasked, and the full server masks it when it ingests the queue. |
| `language` | `HTTP_ACCEPT_LANGUAGE` | column `language` | every event | string | yes | The visitor's preferred language: the first language of the Accept-Language header, as language and region (for example en-US, or zh-TW for zh-Hant-TW), or the language alone when the header names no region. |
| `ts` | `clock` | column `ts` | every event | integer | yes | When OWA received the event, as a Unix timestamp in microseconds, stamped by the server. |

### Derived at ingest

| Property | Derived from | Stored in | Events | Type | Required | Description |
|---|---|---|---|---|---|---|
| `browser_type` | `HTTP_USER_AGENT` | column `browser_type` | every event | string | yes | The browser's name, from the user agent. Absent for an agent the parser does not recognise. |
| `browser_version` | `HTTP_USER_AGENT` | column `browser_version` | every event | string | no | The browser's version, from the user agent. |
| `city` | `ip_address` | column `city` | every event | string | yes | The visitor's city, looked up from their IP address. |
| `country` | `ip_address` | column `country` | every event | string | yes | The visitor's country, looked up from their IP address. |
| `country_code` | `ip_address` | column `country_code` | every event | string | yes | The visitor's two-letter country code, looked up from their IP address. |
| `device_brand` | `HTTP_USER_AGENT` | column `device_brand` | every event | string | no | The device's manufacturer, from the user agent. Absent when the user agent does not name one, as for a crawler. |
| `device_model` | `HTTP_USER_AGENT` | column `device_model` | every event | string | no | The device's model, from the user agent. Absent when the user agent does not name one, such as the K of a reduced Android user agent. |
| `device_type` | `HTTP_USER_AGENT` | column `device_type` | every event | string | no | The kind of device, from the user agent: desktop, mobile or tablet. An Android device whose user agent has no Mobile token is a tablet; an iPad whose Safari asks for the desktop site is a desktop. Absent when the device cannot be identified. |
| `goal_trigger_event_name` | `event_type` | column `goal_trigger_event_name` | every event | string | no | On a goal event, the name of the event that met the goal. Set by OWA at ingest, on goal events only. |
| `hhmm` | `ts` | column `hhmm` | every event | integer | yes | The time of day the event was received, as HHMM (2330) in the install's timezone. |
| `host` | `page_location` | column `host` | every event | string | yes | The host name of the page, taken from its URL. |
| `is_goal_event` | `event_type` | column `is_goal_event` | every event | boolean | no | Whether the event is a goal event. Set by OWA at ingest. |
| `os` | `HTTP_USER_AGENT` | column `os` | every event | string | yes | The operating system's name, from the user agent. Absent for an agent the parser does not recognise. |
| `os_version` | `HTTP_USER_AGENT` | column `os_version` | every event | string | no | The operating system's version, from the user agent. Absent where a reduced user agent sends the same version for every release: Windows NT 10.0, macOS 10.15.7, ChromeOS 14541.0.0, and Android 10 with the model K. |
| `page_path` | `page_location` | column `page_path` | every event | string | no | The path of the page's URL, decoded, with a directory index page name, such as index.html, and a trailing slash removed. |
| `page_query` | `page_location` | column `page_query` | every event | string | no | The query string of the page's URL as the tracker sent it, without OWA's own parameters or campaign parameters. |
| `prior_touch_ad` | `visitor_id` | column `prior_touch_ad` | `page_view`, `session_start`, `first_visit` | string | no | The ad of the returning visitor's most recent non-direct visit before this session, from the visitor store. Absent when there was none. |
| `prior_touch_campaign` | `visitor_id` | column `prior_touch_campaign` | `page_view`, `session_start`, `first_visit` | string | no | The campaign of the returning visitor's most recent non-direct visit before this session, from the visitor store. Absent when there was none. |
| `prior_touch_medium` | `visitor_id` | column `prior_touch_medium` | `page_view`, `session_start`, `first_visit` | string | no | The medium of the returning visitor's most recent non-direct visit before this session, from the visitor store. Absent when there was none. |
| `prior_touch_referer_host` | `visitor_id` | column `prior_touch_referer_host` | `page_view`, `session_start`, `first_visit` | string | no | The referring host of the returning visitor's most recent non-direct visit before this session, from the visitor store. Absent when there was none. |
| `prior_touch_source` | `visitor_id` | column `prior_touch_source` | `page_view`, `session_start`, `first_visit` | string | no | The source of the returning visitor's most recent non-direct visit before this session, from the visitor store. Absent when there was none. |
| `prior_touch_ts` | `visitor_id` | column `prior_touch_ts` | `page_view`, `session_start`, `first_visit` | integer | no | When the returning visitor's most recent non-direct visit before this session happened, as a Unix timestamp in microseconds, from the visitor store. Absent when there was none. |
| `referer_host` | `HTTP_REFERER` | column `referer_host` | every event | string | no | The host name of the referring page, empty when it is one of the site's own. |
| `referer_query` | `HTTP_REFERER` | column `referer_query` | every event | string | no | The query string of the referring page's URL as the tracker sent it, without the parameters named in the query_string_filters setting. |
| `revenue` | `ct_value`, `ct_total`, `ct_tax`, `ct_shipping`, `ct_line_items`, `ct_order_id` | column `revenue` | `purchase`, `refund` | integer | no | The order's revenue excluding tax and shipping, in the currency's minor units; on a refund, the amount refunded. Calculated by OWA from the order values. |
| `spam_rules` | `HTTP_USER_AGENT`, `page_location`, `site_id` | column `spam_rules` | every event | string | no | The spam rules the beacon met, each with its points, highest first, as NAME=points. Empty when it met none. Set by OWA at ingest. |
| `spam_score` | `HTTP_USER_AGENT`, `page_location`, `site_id` | column `spam_score` | every event | string | no | The beacon's spam score: the sum of the points of the spam rules it met, 0.0 when it met none. Set by OWA at ingest. A beacon whose score reaches the spam threshold is not stored. |
| `state` | `ip_address` | column `region` | every event | string | yes | The visitor's state or region, looked up from their IP address. |
| `tagged_ad` | `page_location` | column `tagged_ad` | `page_view`, `session_start`, `first_visit` | string | no | The ad the landing page's URL was tagged with, read by OWA from the URL. Absent when the URL carried no ad tag. |
| `tagged_campaign` | `page_location` | column `tagged_campaign` | `page_view`, `session_start`, `first_visit` | string | no | The campaign name the landing page's URL was tagged with, read by OWA from the URL. Absent when the URL carried no campaign tag. |
| `tagged_medium` | `page_location` | column `tagged_medium` | `page_view`, `session_start`, `first_visit` | string | no | The campaign medium the landing page's URL was tagged with, read by OWA from the URL. Absent when the URL carried no medium tag. |
| `tagged_source` | `page_location` | column `tagged_source` | `page_view`, `session_start`, `first_visit` | string | no | The campaign source the landing page's URL was tagged with, read by OWA from the URL. Absent when the URL carried no source tag. |
| `tagged_terms` | `page_location` | column `tagged_search_terms` | `page_view`, `session_start`, `first_visit` | string | no | The search terms the landing page's URL was tagged with, read by OWA from the URL. Absent when the URL carried no terms tag. |
| `target_host` | `target_url` | column `target_host` | `click`, `file_download` | string | no | The host name of the clicked link's URL. |
| `value` | `revenue` | column `value` | every event | integer | no | What a goal event is worth, in minor units of its currency. Set by OWA at ingest, on goal events only. |
| `yyyymmdd` | `ts` | column `yyyymmdd` | every event | integer | yes | The date the event was received, as YYYYMMDD in the install's timezone. |

<!-- END GENERATED: event-properties -->

### How values are stored

- A value its property's type refuses is stored as empty: text sent for a number, such as `49,17` for `ct_total`, or a list for a one-value property, such as `p_t[]=x`. The rest of the event is stored.
- A number its column cannot hold, such as a `scroll_depth` of 200, is stored as empty.
- Every URL OWA stores (`page_location`, `HTTP_REFERER`, `target_url`, `form_destination`) is stored without its fragment, without the **URL Parameters** (`query_string_filters`), `owa_overlay` and `owa_state`, and at most 1024 characters long. A site that routes on the fragment sends each route as a page view with its own path, `trackPageView('/route')`.
- A click on a link whose scheme is not `http` or `https`, such as `mailto:` or `tel:`, is stored with no `target_url`.
- `ct_order_id` sent as the text `undefined` or `null` is stored as empty. Two order ids that differ only in case are two orders.
- `currency` is stored on purchases, refunds and goal events only. A refund that sends no currency takes its purchase's.

## Custom properties

You name these yourself and set them with `setEventProperty` or `setUserProperty`. The tracker sends a value under the number prefix when it is a finite JavaScript number, and under the text prefix otherwise.

<!-- BEGIN GENERATED: custom-properties -->

| Prefix | Describes | Value | Tracker command |
|---|---|---|---|
| `epn_` | this event | number | `setEventProperty` |
| `eps_` | this event | text | `setEventProperty` |
| `vpn_` | the visitor | number | `setUserProperty` |
| `vps_` | the visitor | text | `setUserProperty` |

A name after the prefix must match `/^[A-Za-z][A-Za-z0-9_]{0,39}$/`. Up to 25 custom properties are kept per event, in each scope.

<!-- END GENERATED: custom-properties -->

| Scope | Where it is stored |
|---|---|
| Event (`eps_`, `epn_`) | The event's `params`, under the name without its prefix |
| Visitor (`vps_`, `vpn_`) | The visitor store (`owa_visitor_acquisition`). The last value set wins |

A value sent under a number prefix that is not a number is dropped. An empty value is ignored. An event property named as one of OWA's own params, such as `coupon`, `items` or `form_id` (`params.<name>` in **Stored in** above), is dropped, with a notice in the error log.

To report on a custom property, register it as a [[custom dimension|Custom-Dimensions]].

## Changes from 1.x

- Goal event definitions migrated from 1.x count **Once per session**.
- A 1.x tracker still cached in a browser, or a client written for 1.x, sends 1.x's event names. `base.page_request`, `dom.click` and `ecommerce.transaction` are renamed `page_view`, `click` and `purchase`, and `track.action` becomes a [[custom event|Custom-Events#changes-from-1x]]. `base.feed_request` and `dom.stream` are refused. The 1.x property names `log.php` still reads are on [[Sending Events|Sending-Events#changes-from-1x]].
