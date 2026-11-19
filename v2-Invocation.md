> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Invocation]].

Events reach OWA from one of two clients:

| Client | Use it for |
|---|---|
| [The tracking tag](#the-tracking-tag) | Web pages. The tracker records page views, clicks, forms, scrolling and the rest by itself |
| [The OWA PHP SDK](#the-owa-php-sdk) | PHP applications. Page views, actions and purchases: see the table below |

Both send their events to `log.php`. Requests built by hand are not supported: the wire format is the tracker's, and it changes with the tracker. What happens to a request once it arrives is on [[Tracking Event Pipeline|v2-Tracking-Event-Pipeline]].

## The tracking tag

Paste the Profile's tag into your pages. It loads the Profile's tracking bundle, which holds the tracker and the Profile's tag settings. See [[Tracking Tag|v2-Tracking-Tag]] for the tag, and [[Javascript Tracker|v2-Javascript-Tracker]] for the commands a page can queue.

## The OWA PHP SDK

The [OWA PHP SDK](https://github.com/Open-Web-Analytics/owa-php-sdk) sends 1.x-format beacons. Against 2.0, **page views, purchases and actions are recorded; feeds and delayed transactions are not.** Its REST client works with an application password.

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
| `trackAction()` | `track.action` | Recorded as a custom event named from the action, with `group`, `label` and `value` as its properties |
| `trackSyndicationFeed()` | `base.feed_request` | **Refused.** 2.0 has no feed tracking |
| `addTransaction()` and `trackTransaction()`, no line items | `ecommerce.transaction` | Recorded as `purchase`. Revenue is the total less tax and shipping. City, state and country are dropped |
| The same with `addTransactionLineItem()` | Line items as bracketed keys (`owa_ct_line_items[0][li_sku]=…`) | Recorded as `purchase`. Each line item keeps the SDK's 1.x keys (`li_sku`, `li_product_name`, …); 2.0's own are `item_id`, `item_name`, `price` and `quantity` |
| `addTransaction()` with a session id, for a delayed transaction | A stateless event with `original_session_id` | **Dropped.** It carries no visitor id or session id, and 2.0 does not read `original_session_id` |
| `trackStatelessEvent()` | The event's own properties and the site id | Dropped unless the event sets `visitor_id` and `session_id` itself |
| The `trafficAttributionMode` and `campaignAttributionWindow` options | An `attribs` property | Dropped. Attribution is worked out by the server: see [[Channels and Attribution\|v2-Channels-and-Attribution]] |
| `createSites()` with `app_password` | `Authorization: Bearer` | Works: `listSites()` and `addSite()` call `GET` and `POST /base/v1/sites`. See [[Application Passwords\|v2-Application-Passwords]] |
| `createSites()` with `api_key` and `auth_key` | `X-API-KEY` and `X-SIGNATURE` | **Refused** with a 401 |

The SDK forwards the visitor's user agent, language and address as request headers, as `log.php` expects. Under spam detection **Strict**, a request that claims a current browser and lacks the `Sec-Fetch-Mode` header a browser sends scores 5.0 (`NO_FETCH_METADATA`), and the default threshold blocks it. Use **Normal** with the SDK. See [[Spam Detection|v2-Spam-Detection]].

## Beacons in the 1.x format

`log.php` accepts what a cached 1.x tag or the PHP SDK sends: `owa_`-prefixed long names and 1.x's event names.

| 1.x event name | In 2.0 |
|---|---|
| `base.page_request` | `page_view` |
| `dom.click` | `click` |
| `ecommerce.transaction` | `purchase` |
| `track.action` | A custom event named from the action, as the 1.x migration names it: see [[Action Tracking\|v2-Action-Tracking]] |
| `base.feed_request`, `dom.stream` and any other name with a dot | Refused |

The 1.x property names `page_url`, `nps`, `user_name` and `email_address` are read as `page_location`, `num_prior_sessions`, and the user properties `user_name` and `user_email`. Custom variables `cv1` to `cv5`, sent as `name=value`, are stored under their names. 1.x's `owa_original_session_id` is not read.

A 1.x-format beacon, which carries no `_v`, has its values URL-decoded a second time, as 1.x did. A 2.0 tracker's beacon is decoded once.

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| The tag loaded the generic `owa.tracker.js` | The tag loads the Profile's tracking bundle. A 1.x tag still works |
| `owa_`-prefixed long names on the wire | Short wire keys. The old names are still read |
| The PHP SDK sent page views, actions, feed requests and transactions | Page views, purchases and actions are recorded. See the table above |
| Events could be posted to `log.php` by hand | Not supported: send them with the tracker or the SDK |
