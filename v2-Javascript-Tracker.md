> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Javascript Tracker|Javascript-Tracker]].

The tracker is the JavaScript that runs on your pages and sends events to OWA. A Profile's tracking tag loads it (see [[Tracking Tag|v2-Tracking-Tag]]). You talk to it through the command queue, `owa_cmds`:

```javascript
owa_cmds.push(['trackPageView']);
owa_cmds.push(['setOption', 'scrollThresholds', [25, 50, 75, 100]]);
```

A command pushed before the tracker has loaded runs once it has, in the order it was pushed.

## Features the tracker starts

Once the commands queued before it loaded have run, the tracker starts each feature named in its `features` option. A feature the page already started is not started a second time.

| Tag | Features started |
|---|---|
| A Profile's bundle tag | The features the Profile's tag settings turn on |
| A [classic tag](v2-Tracking-Tag#the-classic-tag) | The features the Profile had on when the tag was copied |
| A hand-written tag or a tag from 1.x | The default list, marked **yes** below |

Each feature, the Profile tag setting that turns it on, and whether it is in the default list:

<!-- BEGIN GENERATED: tracker-features -->

| Setting | Command | Status label | In the default `features` list |
|---|---|---|---|
| **Track Page Views** (`tracker_page_views`) | `trackPageView` | Page views | — |
| **Track Clicks** (`tracker_clicks`) | `trackClicks` | Clicks | yes |
| **Track Forms** (`tracker_forms`) | `trackForms` | Forms | yes |
| **Track Scroll Depth** (`tracker_scroll`) | `trackScroll` | Scroll depth | yes |
| **Track Site Search** (`tracker_site_search`) | `trackSiteSearch` | Site search | yes |
| **Track JavaScript Errors** (`tracker_exceptions`) | `trackExceptions` | JavaScript errors | yes |
| **Track Route Changes** (`tracker_route_changes`) | `trackRouteChanges` | Route changes | no |
| **Record Page Interactions** (`record`, Domstream module) | `trackDomStream` | Page interaction recording | no |

A row marked — in the last column is a hit the tag queues, not a feature the tracker starts.

<!-- END GENERATED: tracker-features -->

Route changes are not in the default list because a single-page app that sends its own page view per route would count each route twice with `trackRouteChanges` on.

Page views are not a feature. Send them with `trackPageView`, which the bundle and classic tags queue for you.

To turn one feature off on a page, set `disabledFeatures`. To replace the list, set `features`. Queue either before the tag:

```javascript
owa_cmds.push(['setOption', 'disabledFeatures', ['trackScroll']]);
owa_cmds.push(['setOption', 'features', ['trackClicks', 'trackForms']]);
```

## Browsers that are not tracked

The tracker runs no command and sends nothing when the browser reports one of these:

| Signal | When | Turned off by |
|---|---|---|
| Do Not Track | `navigator.doNotTrack` (or the legacy `msDoNotTrack`) is `"1"` | the option `honorPrivacySignals` set to `false` |
| Global Privacy Control | `navigator.globalPrivacyControl` is `true` | the option `honorPrivacySignals` set to `false` |
| Automation | `navigator.webdriver` is `true` | `window.owa_track_automated_browsers = true`, set before the tracker loads |

The decision is made in the browser when the tracker loads, before any queued command runs, so a refused browser sends no event and the server never sees it.

The tracker reads `honorPrivacySignals` from the queue at that point. Queue it in the tag, before or after the other commands. Setting it on a tracker that is already running changes nothing. It works the same under a Profile's bundle tag and a [classic tag](v2-Tracking-Tag#the-classic-tag):

```javascript
owa_cmds.push(['setOption', 'honorPrivacySignals', false]);
```

`honorPrivacySignals` does not admit automated browsers. `owa_track_automated_browsers` is for automating your own site, such as end-to-end tests or synthetic monitoring. A refused automated browser writes one line to the console that names the cause.

Upgrading from 1.x: 1.x honours only Do Not Track, with no way to turn it off. 2.0 also honours Global Privacy Control.

## Commands

<!-- BEGIN GENERATED: tracker-methods -->

| Command | Description |
|---|---|
| [`addTransaction`](#addtransaction) | Open a purchase, to which addTransactionLineItem() adds items and which trackTransaction() sends. |
| [`addTransactionLineItem`](#addtransactionlineitem) | Add an item to the transaction addTransaction() opened. |
| [`checkForLinkedState`](#checkforlinkedstate) | Read visitor and session state passed on the URL by OWA running on another domain, as shareStateByLink() or shareStateByPost() sends it. |
| [`config`](#config) | Create the tracker for a site. The same as setSiteId when it is the first command for a tracker. |
| [`makeEvent`](#makeevent) | A new, empty event object, for building an event by hand and sending it with trackEvent(). Called on the tracker object, not through the queue. |
| [`pause`](#pause) | Stop this tracker sending events until restart(). |
| [`pause-owa`](#pause-owa) | Stop applying commands, from this one on, until `unpause-owa`. Commands pushed meanwhile are dropped, not held. |
| [`restart`](#restart) | Resume sending after pause(). |
| [`setApiEndpoint`](#setapiendpoint) | The URL of the install's REST API, used by the overlays that draw report data on the page. |
| [`setConsentState`](#setconsentstate) | Record what the page's consent state is at this moment. |
| [`setContentGroup`](#setcontentgroup) | Set the content group of the page's events: an author-assigned grouping such as a section, template or topic. |
| [`setCookieDomain`](#setcookiedomain) | The domain OWA's cookies are set on. |
| [`setCurrency`](#setcurrency) | The currency revenue is denominated in, as an ISO 4217 code. |
| [`setDebug`](#setdebug) | Log what the tracker does to the browser console. |
| [`setDomstreamSampleRate`](#setdomstreamsamplerate) | Percent of page loads trackDomStream records, 0-100. Provided by the Domstream module. |
| [`setEndpoint`](#setendpoint) | The base URL of the OWA install, ending in `/`. Beacons go to its log.php unless setLoggerEndpoint() says otherwise. |
| [`setEventProperty`](#seteventproperty) | A custom value describing this event. |
| [`setLoggerEndpoint`](#setloggerendpoint) | The URL beacons are sent to, when that is not the install's own log.php. |
| [`setOption`](#setoption) | Set a tracker option. The options are listed under Tracker options. |
| [`setPageTitle`](#setpagetitle) | The title reported for this page, in place of the document's title. |
| [`setPageType`](#setpagetype) | A type for this page, such as `article` or `product`. |
| [`setSearchQueryParams`](#setsearchqueryparams) | Which query parameters carry a site-search term. |
| [`setSiteId`](#setsiteid) | The site (Profile) id every event is sent for. |
| [`setTrackUrlFragments`](#settrackurlfragments) | Keep the #fragment as part of the page's URL. Route changes are then compared with the fragment too. |
| [`setUserId`](#setuserid) | The site's own id for a logged-in person. |
| [`setUserProperty`](#setuserproperty) | A custom value describing the visitor. |
| [`shareStateByLink`](#sharestatebylink) | Navigate to a URL on another domain, carrying this visitor's state on it so the OWA tracker there continues the same visitor and session. |
| [`shareStateByPost`](#sharestatebypost) | Submit a form to another domain, carrying this visitor's state in its action URL, as shareStateByLink() does for a link. |
| [`trackClicks`](#trackclicks) | Send a `click` event for each click on the page, and classify clicks on links to other sites and on downloads. |
| [`trackCustomEvent`](#trackcustomevent) | Logs a custom event from an event type and a plain properties object. |
| [`trackDomStream`](#trackdomstream) | Record this page load's pointer movement, scrolling, clicks and key presses (never which key), if it falls in domstreamSampleRate. Provided by the Domstream module. |
| [`trackEvent`](#trackevent) | Send an event object built with makeEvent(). Called on the tracker object; from a tag, use trackCustomEvent(). |
| [`trackExceptions`](#trackexceptions) | Report an uncaught script error as an `exception` event. |
| [`trackForms`](#trackforms) | Track form interaction: one form_start per form, and form_submit on send. |
| [`trackPageView`](#trackpageview) | Send a page view for this page. |
| [`trackPurchase`](#trackpurchase) | Record a purchase in one call. |
| [`trackRefund`](#trackrefund) | Record a refund of a purchase, whole or in part. |
| [`trackRouteChanges`](#trackroutechanges) | Track route changes in a single-page application as page views. |
| [`trackScroll`](#trackscroll) | Report how far down each page view the visitor scrolls: one `scroll` event per page view, at the deepest scrollThresholds mark reached, and only after the visitor has scrolled. |
| [`trackSiteSearch`](#tracksitesearch) | Raise view_search_results when the page is a site-search results page. |
| [`trackTransaction`](#tracktransaction) | Send the purchase addTransaction() opened. |
| [`unpause-owa`](#unpause-owa) | Apply commands again after `pause-owa`. |

### addTransaction

```js
addTransaction( order_id, order_source, total, tax, shipping, gateway, city, state, country )
```

Open a purchase, to which addTransactionLineItem() adds items and which trackTransaction() sends.

- `order_id` (string)
- `order_source` (string) — e.g. the store's name
- `total` (number)
- `tax` (number)
- `shipping` (number)
- `gateway` (string) — the payment method

```js
owa_cmds.push(['addTransaction', 'T-1001', 'Web store', 59.98, 4.90, 5.99, 'card']);
owa_cmds.push(['addTransactionLineItem', 'T-1001', 'SKU-1', 'Blue mug', 'Kitchen', 19.99, 2]);
owa_cmds.push(['trackTransaction']);
```

### addTransactionLineItem

```js
addTransactionLineItem( order_id, sku, product_name, category, unit_price, quantity )
```

Add an item to the transaction addTransaction() opened.

- `order_id` (string)
- `sku` (string)
- `product_name` (string)
- `category` (string)
- `unit_price` (number)
- `quantity` (number)

### checkForLinkedState

```js
checkForLinkedState()
```

Read visitor and session state passed on the URL by OWA running on another domain, as shareStateByLink() or shareStateByPost() sends it.

### config

```js
config( site_id )
```

Create the tracker for a site. The same as setSiteId when it is the first command for a tracker.

- `site_id` (string)

### makeEvent

```js
makeEvent()
```

A new, empty event object, for building an event by hand and sending it with trackEvent(). Called on the tracker object, not through the queue.

### pause

```js
pause()
```

Stop this tracker sending events until restart().

### pause-owa

```js
pause-owa()
```

Stop applying commands, from this one on, until `unpause-owa`. Commands pushed meanwhile are dropped, not held.

```js
owa_cmds.push(['pause-owa']);
```

### restart

```js
restart()
```

Resume sending after pause().

### setApiEndpoint

```js
setApiEndpoint( url )
```

The URL of the install's REST API, used by the overlays that draw report data on the page.

- `url` (string)

### setConsentState

```js
setConsentState( value )
```

Record what the page's consent state is at this moment.

- `value` (string) — `granted` or `denied`

### setContentGroup

```js
setContentGroup( value )
```

Set the content group of the page's events: an author-assigned grouping such as a section, template or topic.

- `value` (string)

### setCookieDomain

```js
setCookieDomain( domain )
```

The domain OWA's cookies are set on.

- `[domain]` (string) — e.g. example.com

### setCurrency

```js
setCurrency( value )
```

The currency revenue is denominated in, as an ISO 4217 code.

- `value` (string) — e.g. USD

### setDebug

```js
setDebug( bool )
```

Log what the tracker does to the browser console.

- `bool` (boolean) — true to log, false to stop

### setDomstreamSampleRate

```js
setDomstreamSampleRate( value )
```

Percent of page loads trackDomStream records, 0-100. Provided by the Domstream module.

- `value` (number)

### setEndpoint

```js
setEndpoint( endpoint )
```

The base URL of the OWA install, ending in `/`. Beacons go to its log.php unless setLoggerEndpoint() says otherwise.

- `endpoint` (string)

### setEventProperty

```js
setEventProperty( name, value )
```

A custom value describing this event.

- `name` (string) — letters, digits and underscores, starting with a letter, at most 40
- `value` (string|number) — a number is stored as a number

### setLoggerEndpoint

```js
setLoggerEndpoint( url )
```

The URL beacons are sent to, when that is not the install's own log.php.

- `url` (string) — the directory log.php is in, ending in `/`

### setOption

```js
setOption( name, value )
```

Set a tracker option. The options are listed under Tracker options.

- `name` (string)
- `value` (*)

```js
owa_cmds.push(['setOption', 'scrollThresholds', [50, 90]]);
```

### setPageTitle

```js
setPageTitle( title )
```

The title reported for this page, in place of the document's title.

- `title` (string)

### setPageType

```js
setPageType( type )
```

A type for this page, such as `article` or `product`.

- `type` (string)

### setSearchQueryParams

```js
setSearchQueryParams( params )
```

Which query parameters carry a site-search term.

- `params` (string[]) — parameter names, tried in order

### setSiteId

```js
setSiteId( site_id )
```

The site (Profile) id every event is sent for.

- `site_id` (string)

### setTrackUrlFragments

```js
setTrackUrlFragments( value )
```

Keep the #fragment as part of the page's URL. Route changes are then compared with the fragment too.

- `value` (boolean)

### setUserId

```js
setUserId( value )
```

The site's own id for a logged-in person.

- `[value]` (string) — the id; nothing clears it

### setUserProperty

```js
setUserProperty( name, value )
```

A custom value describing the visitor.

- `name` (string) — as setEventProperty()
- `value` (string|number)

### shareStateByLink

```js
shareStateByLink( url )
```

Navigate to a URL on another domain, carrying this visitor's state on it so the OWA tracker there continues the same visitor and session.

- `url` (string) — the destination

### shareStateByPost

```js
shareStateByPost( form )
```

Submit a form to another domain, carrying this visitor's state in its action URL, as shareStateByLink() does for a link.

- `form` (HTMLFormElement) — the form to submit

### trackClicks

```js
trackClicks()
```

Send a `click` event for each click on the page, and classify clicks on links to other sites and on downloads.

### trackCustomEvent

```js
trackCustomEvent( event_type, properties, block )
```

Logs a custom event from an event type and a plain properties object.

- `event_type` (string) — the event's name
- `[properties]` (Object)
- `[block]` (boolean) — internal; leave unset

```js
owa_cmds.push(['trackCustomEvent', 'video_play', { eps_title: 'Intro', epn_seconds: 42 }]);
```

### trackDomStream

```js
trackDomStream()
```

Record this page load's pointer movement, scrolling, clicks and key presses (never which key), if it falls in domstreamSampleRate. Provided by the Domstream module.

### trackEvent

```js
trackEvent( event, block )
```

Send an event object built with makeEvent(). Called on the tracker object; from a tag, use trackCustomEvent().

- `event` (Object)
- `[block]` (boolean) — internal; leave unset

### trackExceptions

```js
trackExceptions()
```

Report an uncaught script error as an `exception` event.

### trackForms

```js
trackForms()
```

Track form interaction: one form_start per form, and form_submit on send.

### trackPageView

```js
trackPageView( url )
```

Send a page view for this page.

- `[url]` (string) — the URL to report, in place of the page's own

### trackPurchase

```js
trackPurchase( purchase )
```

Record a purchase in one call.

- `purchase` (Object)

```js
owa_cmds.push( [ 'trackPurchase', {
    transaction_id: 'T-1001',
    value:    59.98,         // the items: tax and shipping NOT included
    currency: 'USD',
    tax:      4.90,
    shipping: 5.99,
    coupon:   'SPRING',
    affiliation: 'Web store',
    items: [ { item_id: 'SKU-1', item_name: 'Blue mug', price: 19.99, quantity: 2 } ]
} ] );
```

### trackRefund

```js
trackRefund( refund )
```

Record a refund of a purchase, whole or in part.

- `refund` (Object)

```js
owa_cmds.push( [ 'trackRefund', { transaction_id: 'T-1001' } ] );             // all of it
owa_cmds.push( [ 'trackRefund', { transaction_id: 'T-1001', value: 19.99 } ] );
owa_cmds.push( [ 'trackRefund', { transaction_id: 'T-1001',
    items: [ { item_id: 'SKU-1', price: 19.99, quantity: 1 } ] } ] );
```

### trackRouteChanges

```js
trackRouteChanges()
```

Track route changes in a single-page application as page views.

### trackScroll

```js
trackScroll()
```

Report how far down each page view the visitor scrolls: one `scroll` event per page view, at the deepest scrollThresholds mark reached, and only after the visitor has scrolled.

### trackSiteSearch

```js
trackSiteSearch( params )
```

Raise view_search_results when the page is a site-search results page.

- `params` (Array) — query parameter names, defaults to the option

### trackTransaction

```js
trackTransaction()
```

Send the purchase addTransaction() opened.

### unpause-owa

```js
unpause-owa()
```

Apply commands again after `pause-owa`.

```js
owa_cmds.push(['unpause-owa']);
```

### Deprecated commands

These still work.

| Command | Use instead |
|---|---|
| `addOrganicSearchEngine( domain, query_param, prepend )` | Nothing. The server recognises search engines from conf/searchengines.php. |
| `setCustomVar( slot, name, value, scope )` | Use setEventProperty() or setUserProperty(). |
| `setUserName( value )` | Use setUserProperty('user_name', value). |
| `trackAction( action_group, action_name, action_label, numeric_value )` | Use trackCustomEvent( name, { eps_*: ... } ). |

<!-- END GENERATED: tracker-methods -->

## Options

Set an option with `owa_cmds.push(['setOption', '<name>', <value>])`.

<!-- BEGIN GENERATED: tracker-options -->

| Option | Default | Description |
|---|---|---|
| `cookiePersistence` | `true` | **Deprecated.** Use stateStoreExpirations `{v: 0, s: 0}`. false makes every cookie this tracker writes end when the browser closes. |
| `disabledFeatures` | `[]` | Feature commands to skip, such as `trackScroll` or `trackForms`, set on the page by its developer. It applies to whatever pushes the command: a Profile's tracking bundle, or a tag the developer does not control, such as a CMS plugin's. Set it before the feature runs; a feature already started is not stopped. |
| `domstreamFlushInterval` | `3000` | Milliseconds between the chunks of a recording. Provided by the Domstream module. |
| `domstreamMaxChars` | `24000` | Serialised size of a chunk, in characters, kept under a beacon's limit. A chunk is sent early when it reaches this. Provided by the Domstream module. |
| `domstreamMaxDurationMsec` | `1800000` | Milliseconds after which a recording stops. Provided by the Domstream module. |
| `domstreamMaxSamples` | `200` | Samples per chunk. A chunk is sent early when it reaches this. Provided by the Domstream module. |
| `domstreamMoveInterval` | `100` | Minimum milliseconds between two pointer samples. Provided by the Domstream module. |
| `domstreamSampleRate` | `100` | Percent of page loads recorded, 0-100. setDomstreamSampleRate() sets it. Provided by the Domstream module. |
| `downloadExtensions` | `["pdf", "doc", "docx", "xls", "xlsx", "ppt", "pptx", "csv", "txt", "rtf", "zip", "gz", "tar", "rar", "7z", "dmg", "pkg", "exe", "mp3", "wav", "mp4", "mov", "avi", "wmv", "epub", "mobi", "key", "pps", "mpeg", "mpg", "mid", "midi", "wma"]` | File extensions, in lower case, that make a clicked link a download: the click also sends a file_download event. |
| `features` | `["trackClicks", "trackForms", "trackScroll", "trackSiteSearch", "trackExceptions"]` | The features the tracker starts once the page's queued commands have run: every one but route changes and any a module adds, which a page or its Profile turns on itself. Route changes stay off because a single-page app that sends its own page view per route would count each one twice. A Profile's tracking bundle sets it from the Profile's settings; a page turns one off with disabledFeatures, or replaces the list. |
| `getRequestCharacterLimit` | `2000` | The longest beacon URL, in characters, sent as a GET. A longer event is sent as a POST body. |
| `honorPrivacySignals` | `true` | Whether a browser reporting Do Not Track or Global Privacy Control is left untracked; false tracks it. Read from the queue before any command runs, so it has to be queued in the tag; setting it on a tracker that is already running changes nothing. Browsers under automation are refused either way. |
| `logger_endpoint` | `''` | The URL beacons are sent to. setLoggerEndpoint() sets it; empty means the install's own log.php. |
| `scrollThresholds` | `[25, 50, 75, 90]` | The depths, as percentages, a page view's scroll is reported at: the deepest one reached, rounded down to a threshold. |
| `sessionLength` | `1800` | Seconds without an event after which the next event starts a new session. A Profile's tracking bundle sets it from the install's session length. |
| `siteSearchParams` | `["q", "s", "search", "query", "keyword"]` | Query parameters that carry a site-search term, tried in order. Set it with setSearchQueryParams(), which checks it is an array. |
| `stateStoreExpirations` | `{}` | How long each state store's cookie lives, in days, by store: `v` (the visitor) and `s` (the session). 0 ends the cookie when the browser closes. A store not named keeps its shipped lifetime. |
| `trackUrlFragments` | `false` | Whether the #fragment is kept as part of the page's URL, both in the URL sent and in the URL route changes are compared on. Set it with setTrackUrlFragments(). |

<!-- END GENERATED: tracker-options -->
