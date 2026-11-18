> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Invocation]].

Every event reaches OWA as a request to `log.php`. There are three ways to send one:

| Way | Use it for |
|---|---|
| [The tracking tag](#the-tracking-tag) | Web pages. The tracker records page views, clicks, forms, scrolling and the rest by itself |
| [Requests to `log.php`](#sending-events-to-logphp) | Servers, apps and anything else that can make an HTTP request |
| [The OWA PHP SDK](#the-owa-php-sdk) | PHP applications. Page views and simple purchases only: see the table below |

What happens to a request once it arrives is on [[Tracking Event Pipeline|v2-Tracking-Event-Pipeline]].

## The tracking tag

Paste the Profile's tag into your pages. It loads the Profile's tracking bundle, which holds the tracker and the Profile's tag settings. See [[Tracking Tag|v2-Tracking-Tag]] for the tag, and [[Javascript Tracker|v2-Javascript-Tracker]] for the commands a page can queue.

## Sending events to log.php

### The request

Send each event as a `GET` with a query string, or a `POST` with a form-encoded body, to `log.php` under OWA's address: `https://analytics.example.com/log.php`. On an install whose `OWA_TRACKING_URL` is set, send to that address. A JSON body is not read.

`log.php` answers before it reads the event: a 1×1 GIF to a `GET`, a redirect to `blank.php` to a `POST`. The answer says only that the request arrived. An event that is refused is dropped without a response saying so; the reasons are under [What is dropped](#what-is-dropped).

```bash
curl -G 'https://analytics.example.com/log.php' \
  -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:128.0) Gecko/20100101 Firefox/128.0' \
  -H 'Accept-Language: en-US' \
  --data-urlencode 'e_t=page_view' \
  --data-urlencode 'site=REPLACE_WITH_YOUR_SITE_ID' \
  --data-urlencode 'v_id=5193824766512093847' \
  --data-urlencode 's_id=7340012938475610234' \
  --data-urlencode 's_new=1' \
  --data-urlencode 'v_new=1' \
  --data-urlencode 'v_nps=0' \
  --data-urlencode 'p_l=https://www.example.com/pricing?utm_source=newsletter' \
  --data-urlencode 'p_t=Pricing'
```

### What an event carries

| Key | Property | Required | Value |
|---|---|---|---|
| `e_t` | `event_type` | yes | The event's name: one of OWA's events, such as `page_view` or `purchase`, or a custom name |
| `site` | `site_id` | yes | The Profile ID |
| `v_id` | `visitor_id` | yes | The visitor's id. Keep it the same for the visitor |
| `s_id` | `session_id` | yes | The session's id |
| `s_new` | `is_new_session_start` | on the first event of a session | `1` |
| `v_new` | `is_new_visitor_created` | on the first event of a new visitor | `1` |
| `v_nps` | `num_prior_sessions` | should | How many sessions the visitor had before this one: `0` on the first |
| `p_l` | `page_location` | should | The page's full URL. Campaign tags are read from it on the first event of a session |
| `p_t` | `page_title` | should | The page's title |
| `p_r` | `HTTP_REFERER` | no | The URL of the page that referred the visitor |
| `eps_`*name*, `epn_`*name* | — | no | Custom event properties, text and number |
| `vps_`*name*, `vpn_`*name* | — | no | Custom user properties, text and number |

Every property an event can carry, with its key, is on [[Event Properties|v2-Event-Properties#properties]]. A purchase or refund also carries the `o_` keys: see [[Ecommerce Tracking|v2-Ecommerce-Tracking#purchases-sent-from-your-server]].

Each key may also be sent under its long property name (`event_type`, `site_id`, `visitor_id`), or with 1.x's `owa_` prefix (`owa_site_id`). Any other parameter is dropped.

### Visitors and sessions

The sender keeps track of visitors and sessions. OWA does not create a visitor id or a session id, and does not decide when a session starts:

- Use one visitor id for each visitor, for as long as you can recognise them.
- Start a new session id after 30 minutes without an event, and send `s_new=1` on its first event. That event gets a `session_start` beside it.
- Send `v_new=1` on a new visitor's first event. That event gets a `first_visit` beside it.
- Do not send `session_start` or `first_visit` as an event name. They are refused.

### Read from the request

These are taken from the HTTP request, never from parameters:

| Value | From |
|---|---|
| IP address | The first public address in `Client-IP`, `X-Forwarded-For`, `X-Cluster-Client-IP` or `Forwarded-For`, else the connecting address |
| User agent | `User-Agent`. Browser, operating system and device are derived from it |
| Language | `Accept-Language`, its first five characters |
| Time | When OWA received the request. An event cannot be dated |

A server sending on a visitor's behalf forwards the visitor's user agent, language and address in these headers.

### Values

- **Encode each value once.** OWA URL-decodes every value a second time after PHP has decoded the request, so a value containing `%` followed by two hex digits is decoded again.
- **Flags** (`s_new`, `v_new`): send `1`, or leave the key out. Any other non-empty value, `false` included, sets the flag.
- **Amounts** are in major units, such as `59.98`.
- **Line items** (`o_items`) are JSON text, or bracketed keys as the tracker sends them (`o_items[0][item_id]=…`).

### What is dropped

| The event | Result |
|---|---|
| Names a site id the install does not have | Dropped |
| Has a name that is not one of OWA's events and not a legal custom name (a letter, then up to 39 letters, digits and underscores) | Dropped |
| Is named `session_start` or `first_visit` | Dropped |
| Has no visitor id or no session id | Dropped, with a notice in the error log |
| Comes from an address in **Excluded IP Addresses** | Dropped |
| Scores at or over the **Spam Threshold** | Dropped, and counted in `owa_spam_block` |
| Is a `purchase` whose transaction id the Profile already has | Dropped |

### Spam detection

Every request is scored. Under **Spam Detection** **Normal**, the default, only the user agent is scored: a server request that forwards a browser's user agent is not blocked. Under **Strict**, a request that claims a current browser and lacks the `Sec-Fetch-Mode` header a browser sends scores 5.0 (`NO_FETCH_METADATA`), and the default threshold of 5.0 blocks it. Requests from a server need **Normal**. See [[Spam Detection|v2-Spam-Detection]].

### Beacons in the 1.x format

`log.php` accepts what a 1.x tracker, or a client written for 1.x, sends: `owa_`-prefixed long names and 1.x's event names.

| 1.x event name | In 2.0 |
|---|---|
| `base.page_request` | `page_view` |
| `dom.click` | `click` |
| `ecommerce.transaction` | `purchase` |
| `track.action`, `base.feed_request`, `dom.stream` and any other name with a dot | Refused |

The 1.x property names `page_url`, `nps`, `user_name` and `email_address` are read as `page_location`, `num_prior_sessions`, and the user properties `user_name` and `user_email`. Custom variables `cv1` to `cv5`, sent as `name=value`, are stored under their names. 1.x's `owa_original_session_id` is not read.

## The OWA PHP SDK

The [OWA PHP SDK](https://github.com/Open-Web-Analytics/owa-php-sdk) sends 1.x-format beacons. Against 2.0, **page views and purchases are recorded; actions, feeds and delayed transactions are not.** Its REST client works with an application password.

This was determined by comparing what the SDK sends (its source at commit `600cfb9`, October 2026) with what 2.0's `log.php` admits. It has not been run against a 2.0 server.

| SDK call | It sends | On 2.0 |
|---|---|---|
| `trackPageView()` | `base.page_request` | Recorded as `page_view`, with the visitor and session ids, the session and visitor flags, prior sessions, page URL, title, referrer and first-seen times. Campaign tags are read from the page URL |
| `setPageTitle()` | `page_title` | Recorded |
| `setPageType()` | `page_type` | Dropped. 2.0's equivalent is the content group (`p_cg`) |
| `setUserName()` | `user_name` | Recorded as the user property `user_name` |
| `setUserEmail()` | `user_email` | Dropped |
| `setCustomVar()` | `cv1` to `cv5` | Recorded, under the variable's name |
| `setProperty( name, value )` | `name` | Dropped, unless `name` is a 2.0 property or starts with `eps_`, `epn_`, `vps_` or `vpn_` |
| `trackEvent()` with a `TrackingEvent` named for a custom event | That name | Recorded as a custom event. Its properties need the `eps_` or `epn_` prefix |
| `trackAction()` | `track.action` | **Refused.** Send a custom event with `trackEvent()` instead |
| `trackSyndicationFeed()` | `base.feed_request` | **Refused.** 2.0 has no feed tracking |
| `addTransaction()` and `trackTransaction()`, no line items | `ecommerce.transaction` | Recorded as `purchase`. Revenue is the total less tax and shipping. City, state and country are dropped |
| The same with `addTransactionLineItem()` | Line items as bracketed keys (`owa_ct_line_items[0][li_sku]=…`) | Recorded as `purchase`. Each line item keeps the SDK's 1.x keys (`li_sku`, `li_product_name`, …); 2.0's own are `item_id`, `item_name`, `price` and `quantity` |
| `addTransaction()` with a session id, for a delayed transaction | A stateless event with `original_session_id` | **Dropped.** It carries no visitor id or session id, and 2.0 does not read `original_session_id` |
| `trackStatelessEvent()` | The event's own properties and the site id | Dropped unless the event sets `visitor_id` and `session_id` itself |
| The `trafficAttributionMode` and `campaignAttributionWindow` options | An `attribs` property | Dropped. Attribution is worked out by the server: see [[Channels and Attribution\|v2-Channels-and-Attribution]] |
| `createSites()` with `app_password` | `Authorization: Bearer` | Works: `listSites()` and `addSite()` call `GET` and `POST /base/v1/sites`. See [[Application Passwords\|v2-Application-Passwords]] |
| `createSites()` with `api_key` and `auth_key` | `X-API-KEY` and `X-SIGNATURE` | **Refused** with a 401 |

The SDK forwards the visitor's user agent, language and address as request headers, as `log.php` expects. Under spam detection **Strict**, a request forwarding a current browser's user agent is blocked: see [Spam detection](#spam-detection).

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| The tag loaded the generic `owa.tracker.js` | The tag loads the Profile's tracking bundle. A 1.x tag still works |
| `owa_`-prefixed long names on the wire | Short wire keys. The old names are still read |
| The PHP SDK sent page views, actions, feed requests and transactions | Page views and purchases are recorded. See the table above |
