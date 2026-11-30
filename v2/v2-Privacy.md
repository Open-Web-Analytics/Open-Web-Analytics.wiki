> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

What OWA records about visitors, and the settings that limit it.

## The controls

| Control | Where it is set | What it does |
|---|---|---|
| **Honor Privacy Signals** | The **Privacy signals** group of the tracking tag settings: install, Property or Profile | Browsers that send Do Not Track or Global Privacy Control are not tracked. On by default. See [below](#do-not-track-and-global-privacy-control) |
| **Anonymize IP Addresses** | **Tracking Request Processing** on **Settings → Server configuration → General**, or **Privacy and exclusions** on a Profile's **Observation settings** | Masks the IP address before it is stored. Off by default. See [Anonymizing addresses](#anonymizing-addresses) |
| **Excluded IP Addresses** | The same | Requests from these addresses are not recorded. See [Excluding addresses](#excluding-addresses) |
| **URL Parameters** | **Tracking Request Processing**, or **Page URLs** on a Profile's **Observation settings** | Parameters removed from every stored URL. See [Page URLs and page content](#page-urls-and-page-content) |
| **Visitor Cookie Lifetime (days)**, **Session Cookie Lifetime (days)**, **Tracker Cookie Domain** | The **Visits and cookies** group of the tracking tag settings | See [Cookies](#cookies) |
| **Keep event data (months)**, **Keep reporting data (months)** | **Data retention** | How long tracked data is kept. By default nothing is deleted. See [[Data Retention\|v2-Data-Retention]] |
| `OWA_TRUSTED_PROXIES` | `owa-config.php` | Proxies passed over when the visitor's address is chosen. See [Trusted proxies](#trusted-proxies) |

Where the tracking tag settings are set is on [[Tracking Tag|v2-Tracking-Tag#where-each-setting-is-set]], and how a Profile's value overrides the installation's on [[Settings|v2-Settings#how-a-value-is-inherited]].

![A Profile's Privacy and exclusions, with Anonymize IP Addresses overridden and two addresses excluded](images/v2/privacy/profile-privacy.png)

## Do Not Track and Global Privacy Control

![Honor Privacy Signals](images/v2/privacy/privacy-signals.png)

With **Honor Privacy Signals** on, a browser that sends Do Not Track (`navigator.doNotTrack` or `navigator.msDoNotTrack` is `"1"`) or Global Privacy Control (`navigator.globalPrivacyControl` is `true`) gets this:

- No command in `owa_cmds` runs, and no event is sent, page interaction recordings included.
- The tracker erases its own cookies, `owa_v` and every `owa_s_<Profile ID>`, on the page's host and each of its parent domains.

The tracker checks once, when it loads: a signal turned on in an open page takes effect on the next page load. Events sent from your own server, such as with the [[PHP SDK|v2-Sending-Events#the-owa-php-sdk]], are not checked for either signal.

Switched off, browsers that send a signal are tracked like any other. In a hand-written tag, queue `owa_cmds.push(['setOption', 'honorPrivacySignals', false]);` before the tracker loads. A [[classic tag|v2-Tracking-Tag#the-classic-tag]] carries the value the setting had when you copied the tag.

## Consent

`setConsentState` records the page's consent state, `granted` or `denied`, on each event the tracker sends after it. Reports show it as the **Consent State** dimension, **(not set)** when the page set none. Set it on every page, and again when the visitor changes their choice. See [[Javascript Tracker|v2-Javascript-Tracker#setconsentstate]].

OWA sends events and writes cookies whatever the consent state. To send nothing until a visitor consents, add the tracking tag only once they have, or queue `pause-owa` before the tag and `unpause-owa` and `trackPageView` once they consent. See [[Javascript Tracker|v2-Javascript-Tracker#pausing-tracking]].

## IP addresses

### How the address is chosen

OWA reads the `X-Forwarded-For` header and the address of the connection, puts the connection's address last, and reads the list from the right. The visitor's address is the first that is a valid IPv4 or IPv6 address, not in a private or reserved range, and not in `OWA_TRUSTED_PROXIES`.

| Case | Address chosen |
|---|---|
| Every address is private, reserved or trusted, such as a request from inside your network | The leftmost of them |
| An entry that is not an address is reached first | The last address passed before it |
| Nothing usable | None |

A port and IPv6 brackets are removed first: `203.0.113.9:8080` is read as `203.0.113.9`. The address is reported as the **IP Address** dimension.

### Trusted proxies

A load balancer, CDN or reverse proxy with a private address is passed over without configuration. List any proxy with a public address in `owa-config.php`, as addresses or CIDR ranges:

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

It applies to events as they arrive. Events already stored keep the address they were stored with. It is set for the whole installation or per Profile.

### Excluding addresses

OWA records nothing from a request whose address is in **Excluded IP Addresses**, a list separated by commas. Each entry is compared, whole, with the visitor's address before it is masked and with the address as it would be stored. Ranges and wildcards are not supported. With **Anonymize IP Addresses** on, a masked entry such as `203.0.113.0` matches every address that masks to it.

To leave out your own visits, add your addresses here. On WordPress, see [[Integration Plugins|v2-Integration-Plugins#excluding-signed-in-users]].

### On a collector server

A server with the `collector` role cannot read a Profile's **Anonymize IP Addresses** or **Excluded IP Addresses**. It queues each beacon with the full address. The `full` server applies both settings when it ingests the queue.

Until then, the full address is in the queue: the files in `owa-data/queue/` on the collector, or the SQS queue. A beacon that fails to ingest six times moves to the dead-letter queue with its full address. See [[Server Roles|v2-Server-Roles#what-a-collector-reads]].

### Web server logs

An event of up to 2,000 characters is sent to `log.php` in the query string of the request URL. Your web server's access log records these URLs with the visitor's full address. OWA's settings do not apply to that log.

## Geolocation

With the MaxMind GeoIP module active, OWA looks up each event's stored IP address, masked when **Anonymize IP Addresses** is on, and stores the country, city and region. Without the module, no location is stored. See [[MaxMind GeoIP|v2-MaxMind-GeoIP#what-it-records]].

## Visitor identity

The tracker creates a random visitor id and a random session id and keeps them in its cookies. Neither is derived from the IP address or from the browser.

A user id, name or e-mail address is sent only when your page sets it, and is stored as sent:

| Command | Stored |
|---|---|
| `setUserId( id )` | On each event, and in the visitor cookie `owa_v`. Reported as the **User ID** dimension. Call it with no value when the person signs out. See [[Javascript Tracker\|v2-Javascript-Tracker#setuserid]] |
| `setUserProperty( 'user_name', name )`, `setUserProperty( 'user_email', address )` | On the visitor's record |

## Page URLs and page content

| What | Recorded |
|---|---|
| Page URLs | Without the part after `#`, for every URL OWA stores: page, referring, clicked link and form destination |
| URL parameters | Every parameter, except those in **URL Parameters**. Add any parameter that can carry personal data, such as an e-mail address or a token |
| Clicks | The element clicked: its tag, id and class, where on the page the click landed, and for a link, button or image, its text, label or alt text. A click on a text field sends no value |
| Forms | The form's id, name and destination, its first field's id, name and type, and the submit button's text. No field values |
| Page interaction recording | Pointer movement, scrolling, clicks and the count of key presses, never which keys. Off by default; see [[Tracking Tag\|v2-Tracking-Tag#page-interaction-recording]] |

## Cookies

The tracker sets two first-party cookies on the page's domain, and uses no local storage.

| Cookie | Holds | Lifetime |
|---|---|---|
| `owa_v` | The visitor id, when the visitor was first seen, the number of earlier sessions, and the user id | **Visitor Cookie Lifetime (days)**: 364 days after the last visit by default |
| `owa_s_<Profile ID>` | The session id, when the session and the previous session started, when the last event was sent, and the event sequence | **Session Cookie Lifetime (days)**: 364 days after the last visit by default |

**0 days** makes a cookie end when the browser closes. **Tracker Cookie Domain**, such as `example.com`, shares the cookies across subdomains; empty uses the page's own domain. See [[Tracking Tag|v2-Tracking-Tag#cookie-lifetimes]].

`shareStateByLink` and `shareStateByPost` copy the visitor and session state onto a URL for OWA's tracker on another domain to read. See [[Javascript Tracker|v2-Javascript-Tracker#cross-domain-state]].

## Automated browsers

The tracker sends nothing from a browser that reports `navigator.webdriver` as `true`. To track your own automated tests, set `window.owa_track_automated_browsers = true` before the tracker loads. See [[Javascript Tracker|v2-Javascript-Tracker#browsers-that-are-not-tracked]].

## Where visitor data is kept

Where each kind of data is stored is on [[Data Model|v2-Data-Model]], and how long it is kept on [[Data Retention|v2-Data-Retention#everything-20-keeps-and-what-removes-it]]. OWA has no screen or command that deletes or exports one visitor's data; the retention windows delete by age, for every visitor at once.

## Data that leaves your servers

The tracker loads from your OWA server and sends events only to its `log.php`, or to the URL set with `setLoggerEndpoint`. Visitor data is sent elsewhere only in these cases:

| When | Sent to | What |
|---|---|---|
| The MaxMind GeoIP module uses the web service | MaxMind | Each event's stored IP address. See [[MaxMind GeoIP\|v2-MaxMind-GeoIP#the-maxmind-web-service]] |
| Beacons are queued on AWS SQS | The SQS queue in your AWS account | Each beacon, with the full address when a collector queued it. See [[Server Roles\|v2-Server-Roles#collectors-on-aws-sqs]] |

The local GeoLite2 lookup, the user-agent pattern download and the release check send no visitor data. See [[Automatic Updates|v2-Automatic-Updates#what-the-release-check-sends]].

## Roles and Permissions

The install-wide settings and a Profile's **Observation settings** are for administrators. See [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

- 1.x honoured only Do Not Track, and always. 2.0 also honours Global Privacy Control, erases the tracker's cookies when it honours a signal, and has the **Honor Privacy Signals** setting.
- `setConsentState` and the **Consent State** dimension are new.
- 1.x read `Client-IP`, `X-Cluster-Client-IP` and `Forwarded-For` as well as `X-Forwarded-For`. 2.0 reads only `X-Forwarded-For` and the connection's address, with `OWA_TRUSTED_PROXIES`.
- IP addresses migrated from 1.x are copied as 1.x stored them; **Anonymize IP Addresses** does not mask them.
- **Log Requests From Named Users**, `log_visitor_pii` and **Announce New Visitors Via E-mail** are removed. A user id, name and e-mail address are stored as sent.
