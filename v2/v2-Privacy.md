> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

The privacy-related behaviour of OWA's tracker and server, and the settings that control it. Settings are described on [[Settings|v2-Settings]], and the levels a value can be set at on [[Settings|v2-Settings#how-a-value-is-inherited]].

## The controls

| Control | Set in | Scopes | Default | Effect |
|---|---|---|---|---|
| **Honor Privacy Signals** (`tracker_honor_privacy_signals`) | Tracking tag settings | install, property, profile | on | Browsers that send Do Not Track or Global Privacy Control are not tracked |
| `setConsentState` | The page | — | none | Records `granted` or `denied` on each event |
| **Anonymize IP Addresses** (`anonymize_ips`) | **Tracking Request Processing**; a Profile's **Observation settings** | install, profile | off | Masks the stored IP address |
| **Excluded IP Addresses** (`excluded_ips`) | The same | install, profile | empty | Requests from these addresses are not recorded |
| `trusted_proxies` (`OWA_TRUSTED_PROXIES`) | `owa-config.php` | config only | empty | Proxies passed over when the client address is chosen |
| **URL Parameters** (`query_string_filters`) | **Tracking Request Processing**; a Profile's **Observation settings** | install, profile | empty | Parameters removed from stored URLs |
| Cookie lifetimes and domain | Tracking tag settings | See [[Tracking Tag\|v2-Tracking-Tag#tag-settings]] | 364 days; the page's domain | See [Cookies](#cookies) |
| `raw_retention_months`, `cube_retention_months` | **Data retention** | install; install, property | keep everything | See [[Data Retention\|v2-Data-Retention]] |

**Tracking Request Processing** is on **Settings** > **Server configuration** > **General**. A Profile's **Observation settings** is a tab of the Profile's page; the IP settings are under **Privacy and exclusions**, and **URL Parameters** under **Page URLs**. Tracking tag settings are set where [[Tracking Tag|v2-Tracking-Tag#where-each-setting-is-set]] says.

## Do Not Track and Global Privacy Control

When the tracker loads, it checks the browser for a privacy signal:

| Signal | Read from |
|---|---|
| Do Not Track | `navigator.doNotTrack` or `navigator.msDoNotTrack` is `"1"` |
| Global Privacy Control | `navigator.globalPrivacyControl` is `true` |

With **Honor Privacy Signals** on, a browser that sends either one gets this:

- No command in `owa_cmds` runs, and no event is sent, including page interaction recordings.
- The tracker erases its own cookies: `owa_v` and every `owa_s_<Profile ID>`, on the page's host and on each of its parent domains. Other cookies are not touched.
- Nothing is written to the browser console.

The check is made once, when the tracker loads. A signal turned on in a page that is already open takes effect on the next page load.

OWA's server does not read the `DNT` or `Sec-GPC` request headers. Events sent from your own server, such as with the [[PHP SDK|v2-Sending-Events#the-owa-php-sdk]], are not checked for either signal.

### Turning it off

Switch **Honor Privacy Signals** off for the installation, a Property or a Profile. A Profile's tracking bundle then sets the tracker option `honorPrivacySignals` to `false`, and browsers that send a signal are tracked like any other.

In a hand-written tag, queue the option in the tag. The tracker reads it once, when it loads:

```javascript
owa_cmds.push(['setOption', 'honorPrivacySignals', false]);
```

A [[classic tag|v2-Tracking-Tag#the-classic-tag]] carries the value the setting had when you copied the tag.

## Consent

Record the page's consent state with `setConsentState`:

```javascript
owa_cmds.push(['setConsentState', 'granted']);
owa_cmds.push(['setConsentState', 'denied']);
```

| Value | What OWA does |
|---|---|
| `granted` | Stores `granted` in `consent_state` on each event the tracker sends from the page after the command |
| `denied` | Stores `denied` in `consent_state` on those events. Events are still sent and cookies are still written. The tracker does not write back a visitor cookie that has gone missing during the page |
| Not set | `consent_state` is empty (`NULL`). Reports show it as **(not set)** |
| Anything else | Ignored. With `setDebug` on, the console names the value |

The value lasts for the page. Set it on every page, and again when the visitor changes their choice. Earlier events keep the value they were sent with.

`consent_state` is a column of `owa_event_raw` and is reported as the **Consent State** dimension (`consentState`).

OWA does not withhold events or cookies for any consent state. To send nothing until a visitor consents, add the tracking tag to the page only once they have, or queue `pause-owa` before the tag and `unpause-owa` and `trackPageView` once they consent. While paused, no event is sent and no feature starts. See [[Javascript Tracker|v2-Javascript-Tracker#pausing-tracking]].

## IP addresses

### How the address is chosen

OWA reads two values from each tracking request: the `X-Forwarded-For` header and the address of the connection (`REMOTE_ADDR`). It puts the connection's address after the header's addresses and reads the list from the right. The client address is the first one that is:

- a valid IPv4 or IPv6 address,
- not in a private or reserved range, and
- not listed in `trusted_proxies`.

| Case | Address chosen |
|---|---|
| Every address in the list is private, reserved or trusted, such as a request from inside your network | The leftmost of them |
| An entry that is not an address is reached first | The last address passed before it |
| Nothing usable | None |

A port and IPv6 brackets are removed first: `203.0.113.9:8080` is read as `203.0.113.9`, and `[2001:db8::1]:443` as `2001:db8::1`.

OWA does not read `Client-IP`, `X-Cluster-Client-IP`, `Forwarded-For` or `Forwarded`.

The address is stored in `owa_event_raw.ip_address`, and in the Property's reporting cube, and is reported as the **IP Address** dimension (`ipAddress`).

### Trusted proxies

A load balancer, CDN or reverse proxy in front of OWA that has a private address is passed over without configuration. List any proxy with a public address in `owa-config.php`, as addresses or CIDR ranges:

```php
define( 'OWA_TRUSTED_PROXIES', [ '198.51.100.10', '203.0.113.0/24', '2001:db8:1::/48' ] );
```

A server that sends events with the PHP SDK forwards the visitor's address in `X-Forwarded-For`. List that server's address too, or its own address is recorded for every visitor.

When the value is not a list, or an entry is not an address or a CIDR range, OWA answers every request with HTTP 503 and writes the problem to PHP's error log.

### Anonymizing addresses

With **Anonymize IP Addresses** on, OWA masks the address before it is stored:

| Family | Kept | Example |
|---|---|---|
| IPv4 | The first three octets; the last is set to 0 | `203.0.113.57` is stored as `203.0.113.0` |
| IPv6 | The first 64 bits; the rest are set to 0 | `2001:db8:85a3:8d3:1319:8a2e:370:7348` is stored as `2001:db8:85a3:8d3::` |

The setting applies to events as they arrive. Events already stored keep the address they were stored with.

The setting is per Profile or for the whole installation, read for the Profile the event is sent to.

### Excluding addresses

OWA records nothing from a request whose address is in **Excluded IP Addresses**. Separate addresses with commas.

Each entry is compared as text, whole, with two addresses:

- the client address, before it is masked;
- the address as it would be stored, masked when **Anonymize IP Addresses** is on.

An entry matches only one address. Ranges and wildcards are not supported. With **Anonymize IP Addresses** on, an entry in its masked form, such as `203.0.113.0`, matches every address that masks to it. Write each entry in the form `ip_address` holds it.

### On a collector server

A server with the `collector` role has no database, so it cannot read a Profile's **Anonymize IP Addresses** or **Excluded IP Addresses**. It queues each beacon with the address it chose, unmasked. The `full` server applies both when it ingests the queue: it drops an event whose address is excluded for its Profile, then masks the address when the Profile anonymizes.

Until then, the full address is in the queue: the files in `owa-data/queue/` on the collector, or the SQS queue. A beacon that fails to ingest six times moves to the dead-letter queue with its full address (`owa-data/queue/dead-letter/`, or the SQS dead-letter queue). See [[Server Roles|v2-Server-Roles#what-a-collector-reads]].

### Web server logs

An event of up to 2,000 characters (the tracker option `getRequestCharacterLimit`) is sent to `log.php` with its values in the query string of the request URL. Your web server's access log records these URLs with the visitor's full address. OWA's settings do not apply to that log.

## Geolocation

With the MaxMind GeoIP module active, OWA looks up each event's stored IP address and stores `country`, `country_code`, `city` and `region`. With **Anonymize IP Addresses** on, the lookup uses the masked address. Without the module, no location is stored. See [[MaxMind GeoIP|v2-MaxMind-GeoIP#what-it-records]].

## Visitor identity

### Visitor and session ids

The tracker creates a random visitor id and a random session id and keeps them in its cookies. They are stored in `visitor_id` and `session_id` on each event. Neither is derived from the IP address or from the browser.

### Site user ids, names and e-mail addresses

The tracker sends these only when your page sets them:

| Command | Stored in |
|---|---|
| `setUserId( id )` | `owa_event_raw.user_id`, and the visitor cookie `owa_v`. Reported as the **User ID** dimension |
| `setUserProperty( 'user_name', name )` | The visitor's row in `owa_visitor_acquisition`, under `properties` |
| `setUserProperty( 'user_email', address )` | The same |

Call `setUserId` with no value when the person signs out, to clear the id from the visitor cookie. Events sent before `setUserId` keep no id. See [[Javascript Tracker|v2-Javascript-Tracker#setuserid]].

OWA stores `user_id`, `user_name` and `user_email` as the page sends them. To keep one out of storage, do not set it on the page.

### Visits by your own users

OWA records a request from a user signed in to OWA like any other. To leave out your own visits, add your addresses to **Excluded IP Addresses**. On WordPress, see [[Integration Plugins|v2-Integration-Plugins#excluding-signed-in-users]].

## Page URLs and page content

| What | Recorded |
|---|---|
| Page URLs | Without the part after `#`. OWA removes it from every URL it stores, page, referring, clicked link and form destination, whatever the tracker sent |
| URL parameters | Every parameter, except those in **URL Parameters** (`query_string_filters`) and OWA's `owa_overlay` and `owa_state`, which are removed from page URLs, referring URLs, clicked link URLs and form destinations before they are stored |
| Clicks | The element clicked: its tag, id and class, where on the page the click landed, and for a link, button or image, its text, label or alt text. A click on a text field sends no value |
| Forms | The form's id, name and destination, its first field's id, name and type, and the submit button's text. No field values |
| Page interaction recording | Pointer movement, scrolling, clicks and the count of key presses, never which keys. Off by default; see [[Tracking Tag\|v2-Tracking-Tag#page-interaction-recording]] |

Add any URL parameter that can carry personal data, such as an e-mail address or a token, to **URL Parameters**.

## Cookies

The tracker sets two first-party cookies on the page's domain. It uses no local storage.

| Cookie | Holds | Default lifetime | Setting |
|---|---|---|---|
| `owa_v` | The visitor id, when the visitor was first seen, the number of earlier sessions, and the user id set with `setUserId` | 364 days after the last visit | **Visitor Cookie Lifetime (days)** (`tracker_visitor_cookie_days`): install, property |
| `owa_s_<Profile ID>` | The session id, when the session and the previous session started, when the last event was sent, and the event sequence | 364 days after the last visit | **Session Cookie Lifetime (days)** (`tracker_session_cookie_days`): install, property, profile |

- **0 days** makes a cookie end when the browser closes.
- In a hand-written tag, set the lifetimes with the `stateStoreExpirations` option. See [[Tracking Tag|v2-Tracking-Tag#cookie-lifetimes]].
- **Tracker Cookie Domain** (`tracker_cookie_domain`) sets the domain, such as `example.com` to share the cookies across its subdomains. Empty uses the page's own domain. See [[Tracking Tag|v2-Tracking-Tag#cookie-domain]].

`shareStateByLink` and `shareStateByPost` copy the visitor and session state onto a URL, as the `owa_state` parameter, for OWA's tracker on another domain to read. That tracker removes it from the address bar once read. See [[Javascript Tracker|v2-Javascript-Tracker#cross-domain-state]].

## Automated browsers

The tracker sends nothing from a browser that reports `navigator.webdriver` as `true`, and writes one line to the console that names the cause. Its cookies are not erased. To track your own automated tests or monitoring, set `window.owa_track_automated_browsers = true` before the tracker loads. **Honor Privacy Signals** does not change this. See [[Javascript Tracker|v2-Javascript-Tracker#browsers-that-are-not-tracked]].

## Where visitor data is kept

| Data | Where | Keyed by |
|---|---|---|
| Events, with IP address, user id and location | `owa_event_raw` | `visitor_id`, `session_id` |
| Reporting data, a copy of the events with readings added | `owa_event_<property id>`, one per Property | `visitor_id`, `session_id` |
| How the visitor arrived, and their user properties | `owa_visitor_acquisition` | `visitor_id` |
| Page interaction recordings | `owa_domstream_chunk`, `owa_domstream_payload` | `visitor_id`, `session_id` |
| Beacons as they arrived, while the file queue keeps them, with the full IP address when a collector queued them | `owa-data/queue/archive/` and `owa-data/queue/dead-letter/` | — |

How long each is kept, and what deletes it, is on [[Data Retention|v2-Data-Retention#everything-20-keeps-and-what-removes-it]]. By default nothing is deleted.

### Deleting one visitor's data

OWA has no screen, CLI command or REST route that deletes or exports one visitor's data. The retention windows delete by age, for every visitor at once.

## Data that leaves your servers

The tracker loads from your OWA server and sends events only to its `log.php`, or to the URL you set with `setLoggerEndpoint`. OWA sends visitor data elsewhere only in these cases:

| When | Sent to | What |
|---|---|---|
| The MaxMind GeoIP module uses the web service (`OWA_MAXMIND_LOOKUP_METHOD` is `geoip_city_isp_org_web_service`) | MaxMind | Each event's stored IP address. See [[MaxMind GeoIP\|v2-MaxMind-GeoIP#the-maxmind-web-service]] |
| Beacons are queued on AWS SQS | The SQS queue in your AWS account | Each beacon, with the client address, unmasked when a collector queued it. See [[Server Roles\|v2-Server-Roles#collectors-on-aws-sqs]] |

The local GeoLite2 database lookup, the user-agent pattern download (`cmd=ua-update-definitions`) and the release check send no visitor data. See [[Automatic Updates|v2-Automatic-Updates#what-the-release-check-sends]].

## Changes from 1.x

- 1.x honoured only Do Not Track, and always. 2.0 also honours Global Privacy Control, erases the tracker's cookies when it honours a signal, and has the **Honor Privacy Signals** setting.
- `setConsentState` and `consent_state` are new.
- 1.x read `Client-IP`, `X-Cluster-Client-IP` and `Forwarded-For` as well as `X-Forwarded-For`. 2.0 reads only `X-Forwarded-For` and the connection's address, from the right, with `OWA_TRUSTED_PROXIES`.
- IP addresses migrated from 1.x are copied as 1.x stored them. **Anonymize IP Addresses** does not mask them.
- **Log Requests From Named Users** (`log_named_users`), `log_visitor_pii` and **Announce New Visitors Via E-mail** (`announce_visitors`) are removed. `user_id`, `user_name` and `user_email` are stored as sent, and 1.x's `user_name` migrates as `user_id`.
