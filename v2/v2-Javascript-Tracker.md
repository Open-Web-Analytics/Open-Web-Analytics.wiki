> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Javascript Tracker|Javascript-Tracker]].

The tracker is the JavaScript that runs on your pages and sends events to OWA. A Profile's tracking tag loads it (see [[Tracking Tag|v2-Tracking-Tag]]). Send it commands through the command queue, `owa_cmds`:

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
| A hand-written tag | The default list, marked **yes** below |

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

Route changes are not in the default list. With `trackRouteChanges` on, a single-page app that sends its own page view per route counts each route twice.

Page views are not a feature. Send them with `trackPageView`, which the bundle and classic tags queue for you.

To turn one feature off on a page, set `disabledFeatures`. To replace the list, set `features`. Queue either before the tag:

```javascript
owa_cmds.push(['setOption', 'disabledFeatures', ['trackScroll']]);
owa_cmds.push(['setOption', 'features', ['trackClicks', 'trackForms']]);
```

## Page URLs and hash routes

The tracker never sends the part of a URL after `#`. Every event's page URL is the page's URL without it, a click's included, and so is a form's destination when the form has no action. A change to the fragment alone, such as an in-page anchor or a hash route, is not a route change, and `trackRouteChanges` sends no page view for it.

A site that routes on the fragment (`example.com/app#/settings`) sends each route as a page view with its own path:

```javascript
owa_cmds.push(['trackPageView', '/settings']);
```

## Sessions on a page left open

A page left open longer than the session length (`sessionLength`, 1800 seconds by default) with no event starts a new session on its next event, whatever the event is. The engagement time accrued before the gap is discarded: the new session starts with none. A recording chunk (`domstream`) never starts a session; see [How a recording is sent](#how-a-recording-is-sent).

## How a recording is sent

The tracker sends a recording in chunks, each one `domstream` event. A chunk is sent:

- every `domstreamFlushInterval` milliseconds (3000 by default);
- as soon as it holds `domstreamMaxSamples` samples (200 by default) or `domstreamMaxChars` characters (24000 by default);
- when the page is hidden or left.

A recording stops after `domstreamMaxDurationMsec` milliseconds (1800000, 30 minutes, by default), or after its 3600th chunk.

The tracker holds these options to what the server accepts:

| Option | At most |
|---|---|
| `domstreamMaxSamples` | `1000` |
| `domstreamMaxChars` | `28000` |
| `domstreamMaxDurationMsec` | `3600000` (one hour) |

A chunk is sent as a form body, about twice its characters once encoded, and browsers refuse a body over 64 KiB. A chunk over that size is not sent, and the tracker writes a line to its debug log.

The server refuses a whole chunk with more than 1000 samples, more than 65000 characters of samples, or any sample it cannot read, and a chunk past the 3600th of its recording or ending more than an hour after the recording started. It writes the reason to the error log as `domstream: chunk refused -- <reason>`. A chunk delivered twice is stored once.

A chunk passes the same checks as every tracking event: excluded IP addresses, unknown Profiles, excluded users and [[spam detection|v2-Spam-Detection]]. Chunks are not stored in `owa_event_raw`, and appear in no report but **Recordings**.

A chunk carries no engagement time and never starts a session. A new session or new visitor waiting to be marked is marked on the next ordinary event, which also carries the engagement time. A chunk sent after the session's inactivity window does not start a new session, and every chunk of a recording keeps the session of the page view it belongs to.

## Browsers that are not tracked

The tracker runs no command and sends nothing when the browser reports one of these:

| Signal | When | Turned off by |
|---|---|---|
| Do Not Track | `navigator.doNotTrack` (or the legacy `msDoNotTrack`) is `"1"` | the option `honorPrivacySignals` set to `false` |
| Global Privacy Control | `navigator.globalPrivacyControl` is `true` | the option `honorPrivacySignals` set to `false` |
| Automation | `navigator.webdriver` is `true` | `window.owa_track_automated_browsers = true`, set before the tracker loads |

The tracker checks these when it loads, before any queued command runs, and reads `honorPrivacySignals` from the queue at that point. Queue it in the tag, before or after the other commands; setting it on a tracker that is already running changes nothing. It works the same under a Profile's bundle tag and a [classic tag](v2-Tracking-Tag#the-classic-tag):

```javascript
owa_cmds.push(['setOption', 'honorPrivacySignals', false]);
```

`honorPrivacySignals` does not admit automated browsers. `owa_track_automated_browsers` is for automating your own site, such as end-to-end tests or synthetic monitoring. A refused automated browser writes one line to the console that names the cause.

In a browser that is not tracked, `OWATracker` is still defined. Its methods do nothing, so a page that calls one directly does not need to check for it. `shareStateByLink` still goes to the URL and `shareStateByPost` still submits the form, with no state added.

## Pausing tracking

`pause-owa` stops tracking until `unpause-owa`:

```javascript
owa_cmds.push(['pause-owa']);
// later, for example once the visitor consents
owa_cmds.push(['unpause-owa']);
owa_cmds.push(['trackPageView']);
```

While paused, every tracker the queue made sends nothing, including clicks, scrolls and form events from listeners already in place, and the features in the `features` option do not start. Commands pushed while paused are dropped, not held. `unpause-owa` restarts the trackers and starts the features that were held. The page view the tag queued is one of the dropped commands when `pause-owa` comes before it, so push `trackPageView` after `unpause-owa`. This works the same under a Profile's bundle tag and a hand-written tag.

## Cross-domain state

`shareStateByLink( url )` and `shareStateByPost( form )` carry the visitor and session to OWA's tracker on another domain, which reads them with `checkForLinkedState`. The state rides the URL's fragment as `owa_state.<token>`. A user id containing dots, such as an e-mail address, is carried intact.

On arrival, `checkForLinkedState` restores only the stores the tracker shares, and skips a part it cannot read. It then removes the token from the address bar, so the page's events do not carry it. With no state to carry, the link and form are left unchanged.

`shareStateByPost` submits with the browser's `requestSubmit()`, so the form's submit handlers and validation run. Called from the form's own submit handler, it submits the form directly.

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
| [`pause-owa`](#pause-owa) | Stop tracking until `unpause-owa`. Commands pushed meanwhile are dropped, not held; every tracker the queue made stops sending (pause()), so clicks, scrolls and other listeners already bound send nothing; and the default features (clicks, forms, scroll, site search, errors) do not start while paused. |
| [`restart`](#restart) | Resume sending after pause(). A page opened as an overlay stays paused. |
| [`setConsentState`](#setconsentstate) | Record what the page's consent state is at this moment. |
| [`setContentGroup`](#setcontentgroup) | Set the content group of the page's events: an author-assigned grouping such as a section, template or topic. |
| [`setCookieDomain`](#setcookiedomain) | The domain OWA's cookies are set on. |
| [`setCurrency`](#setcurrency) | The currency revenue is denominated in, as an ISO 4217 code. |
| [`setDebug`](#setdebug) | Log what the tracker does to the browser console. |
| [`setDomstreamSampleRate`](#setdomstreamsamplerate) | Percent of page loads trackDomStream records, 0-100. Provided by the Domstream module. |
| [`setEndpoint`](#setendpoint) | The base URL of the OWA install. Beacons go to its log.php unless setLoggerEndpoint() says otherwise. A `/` is added when it does not end in one, and a value that is not a string is ignored. |
| [`setEventProperty`](#seteventproperty) | A custom value describing this event. |
| [`setLoggerEndpoint`](#setloggerendpoint) | The URL beacons are sent to, when that is not the install's own log.php. |
| [`setOption`](#setoption) | Set a tracker option. The options are listed under Options. |
| [`setPageTitle`](#setpagetitle) | The title reported for this page, in place of the document's title. |
| [`setSearchQueryParams`](#setsearchqueryparams) | Which query parameters carry a site-search term. |
| [`setSiteId`](#setsiteid) | The site (Profile) id every event is sent for. |
| [`setUserId`](#setuserid) | The site's own id for a logged-in person. |
| [`setUserProperty`](#setuserproperty) | A custom value describing the visitor. |
| [`shareStateByLink`](#sharestatebylink) | Navigate to a URL on another domain, carrying this visitor's state on it so the OWA tracker there continues the same visitor and session. |
| [`shareStateByPost`](#sharestatebypost) | Submit a form to another domain, carrying this visitor's state in its action URL, as shareStateByLink() does for a link. |
| [`trackClicks`](#trackclicks) | Send a `click` event for each click on the page, and classify clicks on links to other sites and on downloads. |
| [`trackCustomEvent`](#trackcustomevent) | Send a custom event from an event type and a plain properties object. |
| [`trackDomStream`](#trackdomstream) | Record this page load's pointer movement, scrolling, clicks and key presses (never which key), if it falls in domstreamSampleRate. Provided by the Domstream module. |
| [`trackEvent`](#trackevent) | Send an event object built with makeEvent(). Called on the tracker object; from a tag, use trackCustomEvent(). |
| [`trackExceptions`](#trackexceptions) | Report an uncaught script error as an `exception` event. |
| [`trackForms`](#trackforms) | Track form interaction: one form_start per form, and form_submit on send. |
| [`trackPageView`](#trackpageview) | Send a page view for this page. |
| [`trackPurchase`](#trackpurchase) | Record a purchase in one call. |
| [`trackRefund`](#trackrefund) | Record a refund of a purchase, whole or in part. |
| [`trackRouteChanges`](#trackroutechanges) | Track route changes in a single-page application as page views. |
| [`trackScroll`](#trackscroll) | Report how far down each page view the visitor scrolls: a `scroll` event at the deepest scrollThresholds mark reached, and only after the visitor has scrolled. A page view the visitor comes back to and scrolls further sends again, deeper; the Scroll Depth report counts each page view once, at its deepest. |
| [`trackSiteSearch`](#tracksitesearch) | Send a view_search_results event, carrying the search term, when the page is a site-search results page. |
| [`trackTransaction`](#tracktransaction) | Send the purchase addTransaction() opened. |
| [`unpause-owa`](#unpause-owa) | Apply commands again after `pause-owa`: every tracker the queue made sends again (restart()), and default features held by the pause start. Commands dropped during the pause are not replayed. |

### addTransaction

```js
addTransaction( order_id, order_source, total, tax, shipping, gateway, city, state, country )
```

Open a purchase, to which addTransactionLineItem() adds items and which trackTransaction() sends.

- `order_id` (string)
- `order_source` (string) — e.g. the store's name
- `total` (number) — the order total, tax and shipping included
- `tax` (number)
- `shipping` (number)
- `gateway` (string) — the payment method

```js
owa_cmds.push(['addTransaction', 'T-1001', 'Web store', 49.17, 3.20, 5.99, 'card']);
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

Stop tracking until `unpause-owa`. Commands pushed meanwhile are dropped, not held; every tracker the queue made stops sending (pause()), so clicks, scrolls and other listeners already bound send nothing; and the default features (clicks, forms, scroll, site search, errors) do not start while paused.

```js
owa_cmds.push(['pause-owa']);
```

### restart

```js
restart()
```

Resume sending after pause(). A page opened as an overlay stays paused.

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

The base URL of the OWA install. Beacons go to its log.php unless setLoggerEndpoint() says otherwise. A `/` is added when it does not end in one, and a value that is not a string is ignored.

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

Set a tracker option. The options are listed under Options.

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

Send a custom event from an event type and a plain properties object.

- `event_type` (string) — the event's name
- `[properties]` (Object)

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
    value:    39.98,         // the items: tax and shipping NOT included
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

Report how far down each page view the visitor scrolls: a `scroll` event at the deepest scrollThresholds mark reached, and only after the visitor has scrolled. A page view the visitor comes back to and scrolls further sends again, deeper; the Scroll Depth report counts each page view once, at its deepest.

### trackSiteSearch

```js
trackSiteSearch( params )
```

Send a view_search_results event, carrying the search term, when the page is a site-search results page.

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

Apply commands again after `pause-owa`: every tracker the queue made sends again (restart()), and default features held by the pause start. Commands dropped during the pause are not replayed.

```js
owa_cmds.push(['unpause-owa']);
```

<!-- END GENERATED: tracker-methods -->

## Options

Set an option with `owa_cmds.push(['setOption', '<name>', <value>])`.

<!-- BEGIN GENERATED: tracker-options -->

| Option | Default | Description |
|---|---|---|
| `disabledFeatures` | `[]` | Feature commands to skip, such as `trackScroll` or `trackForms`, set on the page by its developer. It applies to whatever pushes the command: a Profile's tracking bundle, or a tag the developer does not control, such as a CMS plugin's. Set it before the feature runs; a feature already started is not stopped. |
| `domstreamFlushInterval` | `3000` | Milliseconds between the chunks of a recording, at most 3600000. Provided by the Domstream module. |
| `domstreamMaxChars` | `24000` | Maximum serialised size of a chunk, in characters, at most 28000. A chunk is sent early when it reaches this. Provided by the Domstream module. |
| `domstreamMaxDurationMsec` | `1800000` | Milliseconds after which a recording stops, at most 3600000. Provided by the Domstream module. |
| `domstreamMaxSamples` | `200` | Samples per chunk, at most 1000. A chunk is sent early when it reaches this. Provided by the Domstream module. |
| `domstreamMoveInterval` | `100` | Minimum milliseconds between two pointer samples. Provided by the Domstream module. |
| `domstreamSampleRate` | `100` | Percent of page loads recorded, 0-100. setDomstreamSampleRate() sets it. A value that is not a number records nothing; one outside 0-100 is held to it. Provided by the Domstream module. |
| `downloadExtensions` | `["pdf", "doc", "docx", "xls", "xlsx", "ppt", "pptx", "csv", "txt", "rtf", "zip", "gz", "tar", "rar", "7z", "dmg", "pkg", "exe", "mp3", "wav", "mp4", "mov", "avi", "wmv", "epub", "mobi", "key", "pps", "mpeg", "mpg", "mid", "midi", "wma"]` | File extensions, in lower case, that make a clicked link a download: the click also sends a file_download event. |
| `features` | `["trackClicks", "trackForms", "trackScroll", "trackSiteSearch", "trackExceptions"]` | The features the tracker starts once the page's queued commands have run. A Profile's tracking bundle sets it from the Profile's settings; a page turns one off with disabledFeatures, or replaces the list. |
| `getRequestCharacterLimit` | `2000` | The longest beacon URL, in characters, sent as a GET. A longer event is sent as a POST body. |
| `honorPrivacySignals` | `true` | Whether a browser reporting Do Not Track or Global Privacy Control is left untracked, with OWA's own cookies erased; false tracks it. Queue it in the tag, before or after the other commands. Setting it on a tracker that is already running changes nothing. Browsers under automation are not tracked either way. |
| `logger_endpoint` | `''` | The URL beacons are sent to. setLoggerEndpoint() sets it; empty means the install's own log.php. |
| `scrollThresholds` | `[25, 50, 75, 90]` | The depths, as percentages, a page view's scroll is reported at: the deepest one reached, rounded down to a threshold. |
| `sessionLength` | `1800` | Seconds without an event after which the next event starts a new session. A Profile's tracking bundle sets it from the install's session length. |
| `siteSearchParams` | `["q", "s", "search", "query", "keyword"]` | Query parameters that carry a site-search term, tried in order. Set it with setSearchQueryParams(). |
| `stateStoreExpirations` | `{}` | How long each state store's cookie lives, in days, by store: `v` (the visitor) and `s` (the session). 0 ends the cookie when the browser closes. A store not named keeps its shipped lifetime. |

<!-- END GENERATED: tracker-options -->

## Changes from 1.x

- A tag copied from 1.x starts the default feature list, as a hand-written tag does. See [[Tracking Tag|v2-Tracking-Tag#changes-from-1x]].
- 1.x honoured only Do Not Track, with no way to turn it off. 2.0 also honours Global Privacy Control.
- The `owa_state` token is a new format. A 2.0 tracker still reads a token from a 1.x tracker; a 1.x tracker does not read one from 2.0.

| 1.x | 2.0 |
|---|---|
| `setPageType( type )` | `setContentGroup( value )` |
| `setUserName( value )` | `setUserProperty( 'user_name', value )` |
| `setCustomVar( slot, name, value, scope )` | `setEventProperty( name, value )`, or `setUserProperty( name, value )` for the `visitor` scope |
| `trackAction( group, name, label, value )` | `trackCustomEvent( name, { eps_…: … } )`. See [[Custom Events\|v2-Custom-Events#changes-from-1x]] |
| `addOrganicSearchEngine( domain, query_param, prepend )` | Nothing: the server recognises search engines from `conf/searchengines.php` |
| The option `cookiePersistence` set to `false` | The option `stateStoreExpirations` set to `{v: 0, s: 0}` |
