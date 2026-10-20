> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Home]].

In 2.0 every Observation Profile has its own **tracking bundle**: one static JavaScript file holding that Profile's tracker settings and the tracker itself. The tag on your pages loads the bundle, so a setting changed in OWA reaches your pages without pasting the tag again.

Open a Profile's **Tracking Tag** screen to see its status, change what it records, and copy its tag. See [[Organizations, Properties and Profiles|Organizations-Properties-and-Profiles]] for how Profiles relate to Properties.

## The bundle

A Profile's bundle is served from:

```
<public_url>public/tracker/<site id>.js
```

OWA writes it by joining files the tracker build already produced, in this order:

| Part | What it is |
|---|---|
| Header | One comment line: `/* owa-bundle 1 config=<hash> build=<hash> */` |
| Preamble | The Profile's settings, as ordinary `owa_cmds` commands |
| Plugin chunks | The code for each optional feature the Profile turns on. Today the only one is page interaction recording (the Domstream module) |
| Core | `owa.tracker.js`, exactly as built |

A plugin chunk is placed before the core so the core finds it already loaded and makes no extra request for it.

The preamble uses **only public tracker commands**: everything a bundle does, a page owner could write by hand in a snippet. It queues commands in two groups around the page's own:

1. **Options** first: `setSiteId`, the session length, cookie lifetimes, cookie domain, site search parameters, scroll thresholds and download extensions.
2. **The page's own commands**, queued on `owa_cmds` before the tag.
3. **Features** last: `trackPageView`, `trackClicks`, `trackForms` and the rest, so a page's `setPageTitle` or `setUserId` is in place before the page view is sent.

If the page queued its own `trackPageView` (a custom URL, or a single-page app), the bundle drops its own, so a view is never counted twice.

The session length is the installation's `session_length` setting, not a tag setting, so the tracker's session window matches the one reports are built with.

### Bundle status on the Tracking Tag screen

| Status | Meaning |
|---|---|
| **Published** *date* | The file on disk matches the Profile's current settings and the current tracker build |
| **Waiting to publish** | The file could not be written when the settings were saved, so a publish is queued for the scheduler. If it stays, check `php cli.php cmd=jobs` |
| **Not published: the tracker has not been built** | There is no tracker build manifest (`modules/Base/build/owa.tracker.manifest.json`). A packaged release ships it. A git checkout needs the JavaScript build first (see [[Installing from Github\|Installing-from-Github]]) |

The screen also shows **Events: Last received** *time ago*, or *None received yet* when the Profile has never received an event. Use it to confirm a newly added tag works.

The **Tracking** row lists what the saved settings have the tracker record, one label per feature: Page views, Clicks, Forms, Scroll depth, Site search, JavaScript errors, Route changes and, with the Domstream module, Page interaction recording.

## Adding the tag

The tag shown on the Tracking Tag screen loads the Profile's bundle:

```html
<link rel="preconnect" href="https://analytics.example.com">
<link rel="dns-prefetch" href="https://analytics.example.com">
<!-- Start Open Web Analytics Tracker -->
<script>var owa_cmds = owa_cmds || [];</script>
<script async src="https://analytics.example.com/public/tracker/REPLACE_WITH_YOUR_SITE_ID.js"></script>
<!-- End Open Web Analytics Code -->
```

Paste it into the `<head>` of every page, once. The URL uses the scheme of OWA's configured `public_url`.

To send what the tracker cannot see for itself, such as a content group, a signed-in user or a purchase, queue commands on `owa_cmds` before the tag:

```html
<script>
  var owa_cmds = owa_cmds || [];
  owa_cmds.push(['setContentGroup', 'Blog']);
</script>
```

See [[Javascript Tracker]] for the commands.

### The classic tag

Under **Classic tag format** the screen also offers the 1.x style of tag. It sets `owa_baseUrl`, writes the Profile's settings into the page as `owa_cmds.push(...)` lines, and loads the generic tracker from `public/base/dist/owa.tracker.js`.

The classic tag carries the settings **as they were when you copied it**. It does not follow later changes on the Tracking Tag screen: copy it again, or edit your copy, after changing them. Use it when you want to configure the tracker by hand or build the tag into your own site's code.

## Tag settings

The settings under **Tracker Settings** decide what the Profile's tracker records. They are built into the bundle.

<!-- BEGIN GENERATED: settings-tracking_tag -->

**Page views** — When the tracker sends a page view, and what identifies the page.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_page_views` | `true` | boolean | install, property, profile | database | **Track Page Views** — Sends a page view when the page loads. |
| `tracker_route_changes` | `false` | boolean | install, property, profile | database | **Track Route Changes** — For single-page applications: sends a page view when the URL changes without a page load. |
| `tracker_url_fragments` | `false` | boolean | install, property, profile | database | **Keep URL Fragments** — Keeps the part of a URL after # in page locations, for sites whose pages are told apart by it. |

**Clicks and downloads** — Clicks on links and other elements, and which links count as downloads.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_clicks` | `true` | boolean | install, property, profile | database | **Track Clicks** — Sends a click event for each click, with the element clicked and where the link led. |
| `tracker_download_extensions` | `pdf, doc, docx, xls, xlsx, ppt, pptx, csv, txt, rtf, zip, gz, tar, rar, 7z, dmg, pkg, exe, mp3, wav, mp4, mov, avi, wmv, epub, mobi, key, pps, mpeg, mpg, mid, midi, wma` | text; Download File Extensions is a comma-separated list of file extensions, without the dot. | install, property, profile | database | **Download File Extensions** — A click on a link to a file with one of these extensions is a download. Separate them with commas. |

**Forms** — A visitor starting and submitting a form.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_forms` | `true` | boolean | install, property, profile | database | **Track Forms** — Sends an event when a visitor starts and when they submit a form. |

**Scroll depth** — How far down each page visitors get.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_scroll` | `true` | boolean | install, property, profile | database | **Track Scroll Depth** — Sends one event per page view the visitor scrolls, at the deepest scroll threshold reached. |
| `tracker_scroll_thresholds` | `25, 50, 75, 90` | text; Scroll Thresholds is a comma-separated list of percentages from 1 to 100. | install, property, profile | database | **Scroll Thresholds** — The scroll depths, in percent of the page, that a page view's deepest point is reported at. Separate them with commas. |

**Site search** — Searches made with your site’s own search box, read from the results page’s URL.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_site_search` | `true` | boolean | install, property, profile | database | **Track Site Search** — Sends a search event when a page’s URL carries one of the site search parameters. |
| `tracker_site_search_params` | `q, s, search, query, keyword` | text; Site Search Parameters is a comma-separated list of URL parameter names. | install, property, profile | database | **Site Search Parameters** — The URL parameters that carry a search term on your site. Separate them with commas. |

**JavaScript errors** — Uncaught errors in your pages’ scripts.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_exceptions` | `true` | boolean | install, property, profile | database | **Track JavaScript Errors** — Sends an event for each uncaught JavaScript error on the page. |

**Visits and cookies** — How long the tracker’s cookies hold a visit and a visitor together, and the domain they are set on.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_session_cookie_days` | `364` | integer; 0–400 | install, property, profile | database | **Session Cookie Lifetime (days)** — How long the session cookie, which carries a visitor’s session history, lasts after their last visit. 0 ends it when the browser closes. At most 400. |
| `tracker_visitor_cookie_days` | `364` | integer; 0–400 | install, property | database | **Visitor Cookie Lifetime (days)** — How long the visitor cookie lasts after a visitor’s last visit. **0 ends it when the browser closes**: every browser session is then a new visitor, so returning visitors and attribution across visits are mostly lost. At most 400, the longest a browser keeps a cookie. |
| `tracker_cookie_domain` | (empty) | text; Tracker Cookie Domain is a domain name, such as example.com. | install, property | database | **Tracker Cookie Domain** — The domain the tracker’s cookies are set on, such as example.com to share them across its subdomains. Empty uses the page’s own domain. |

**Page interaction recording** — Pointer movement, clicks and key presses, recorded so a visit can be played back.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `record` | `false` | boolean | install, property, profile | database | **Record Page Interactions** — Records pointer movement, clicks and key presses (never the keys) so a visit can be played back. |
| `sample_rate` | `100` | integer; 0–100 | install, property, profile | database | **Recording Sample Rate (%)** — The share of page loads recorded, from 0 to 100. |

<!-- END GENERATED: settings-tracking_tag -->

### Where each setting is set

A tag setting can be set for the whole installation, for a Property, or for a single Profile, depending on which levels the setting allows. A Profile follows its Property's value, and a Property follows the installation's, until a value is set at the lower level. On the Tracking Tag screen each field shows the value it inherits and the level it comes from. Switching its **Override** on lets you set a value for this Profile only, and switching it off goes back to the inherited value.

The visitor cookie lifetime and the cookie domain cannot be set per Profile, only per Property or for the installation. The visitor cookie is one cookie per page, shared by every Profile tracked on that page, so its lifetime and domain cannot differ between them.

### Cookie lifetimes

The visitor cookie and the session cookie each take a lifetime in days, from 0 to 400. The lifetime runs from the visitor's last visit. 400 is the longest a browser keeps a cookie.

**0 days ends the cookie when the browser closes.** At 0 for the visitor cookie, every new browser session counts as a new visitor, so returning visitors and attribution across visits are mostly lost.

In a hand-written tag, the same lifetimes are set with the `stateStoreExpirations` option. `v` is the visitor cookie, `s` the session cookie:

```js
owa_cmds.push(['setOption', 'stateStoreExpirations', {v: 90, s: 30}]);
owa_cmds.push(['setOption', 'stateStoreExpirations', {v: 0, s: 0}]);   // both end with the browser
```

A value that is not a whole number of days, or is negative, is ignored and the default lifetime applies.

#### `cookiePersistence` is deprecated

`owa_cmds.push(['setOption', 'cookiePersistence', false])`, added in 1.14.0, makes every tracker cookie end when the browser closes. 2.0 still honours it and writes a debug notice naming the replacement. Replace it with a lifetime of 0 days for each cookie:

```js
owa_cmds.push(['setOption', 'stateStoreExpirations', {v: 0, s: 0}]);
```

0 days is set per cookie, so a site can end the visitor cookie with the browser and keep the session cookie, or the other way round.

### Cookie domain

Empty, the tracker sets its cookies on the page's own domain. Set a domain such as `example.com` to share the cookies across its subdomains, so a visitor moving between `www.example.com` and `shop.example.com` stays one visitor.

### Page interaction recording

With the Domstream module active, the Tracking Tag screen has a **Page interaction recording** group. When recording is on, the bundle includes the recorder's code and its sample rate, the percentage of page loads recorded. When it is off, the recorder's code is left out of the bundle entirely.

## How bundles are published

Nothing stores whether a bundle is up to date. The bundle's header line holds a hash of the settings it was made from and a hash of the tracker build. A bundle is **current** when that line matches what OWA would write now. A saved setting, a new Profile, a changed `public_url` and a new OWA release each produce a header that no longer matches.

| What changed | What publishes |
|---|---|
| A Profile's settings saved on its Tracking Tag screen (**Save and republish**) | That Profile's bundle, at once. If it cannot be written, a publish is queued for the scheduler |
| A new Profile | Its bundle, at once |
| Tag settings saved for a Property or the installation | One queued publish of every Profile's bundle, run by the scheduler within a minute. Several saves within the minute leave one job |
| A deleted Profile | Its bundle is removed |
| A new OWA release with a new tracker build | The update (below) |
| Anything else, such as `OWA_PUBLIC_URL` changed in `owa-config.php` or a rebuilt tracker on a development checkout | Run `php cli.php cmd=publish-trackers` |

Queued publishes run as jobs on the job queue, so they need the scheduler's cron entry. See [[Scheduled Jobs|v2-Scheduled-Jobs]].

### `cmd=publish-trackers`

```bash
php cli.php cmd=publish-trackers             # every bundle that is not current
php cli.php cmd=publish-trackers force=1     # every bundle
php cli.php cmd=publish-trackers site=<id>   # one Profile's
```

It prints how many bundles were published, already current, failed, or removed. A full run also removes the bundles of Profiles that were deleted, archived or are no longer web streams. A run with nothing to do reads one line per Profile.

Bundles are written to a temporary file and renamed into place, so a browser never receives half a bundle. Each Profile's bundle and features file are written to `public/tracker/`, which must be writable by the user OWA runs as, both under the web server and from cron.

### A new release is applied as an update

A release whose tracker build differs from the one the installation was last updated with asks for its update to be applied, even when it changes no schema:

```bash
php cli.php cmd=update
```

Run from the command line, the update republishes every bundle that is not current. Applied from the update notice in the admin screens, it queues one publish for the scheduler instead. Upgrading from 1.x, the same step writes the first bundle for every Profile.

Until it is applied, the admin screens show the update notice. Tracking is unaffected. The **System Health** screen reports a **New tracker** finding while the build and the recorded build differ, and a **Not current** finding while any Profile's bundle is stale or missing.

## Browser caching: `no-cache` is required

A bundle keeps the same URL for its whole life, so browsers must revalidate it on every page view or a change can take hours or days to reach returning visitors. OWA's `.htaccess` sends this for every file under `public/tracker/` and `public/base/dist/`:

```
Cache-Control: no-cache
```

`no-cache` keeps the browser's copy but has it ask the server each time. An unchanged file answers `304 Not Modified`, so the cost is one small request per page view.

On Apache, this needs `mod_headers` and `AllowOverride` for OWA's directory. Without `mod_headers`, the `.htaccess` falls back to `mod_expires` with an expiry of 0 seconds. On another web server, configure the same header for those two directories yourself.

After each publish, and otherwise once a day, `cmd=publish-trackers` fetches one bundle from its public URL and records the `Cache-Control` header it was served with. The Tracking Tag screen's **Updates** row shows the result:

| Updates row | Meaning |
|---|---|
| Changes reach visitors on their next page view | The header is `no-cache` or `max-age=0` |
| This server sends no revalidation header for the tracker | Fix the server configuration as above |
| The cache header could not be checked | The URL did not answer the server's own request with the file, for example because a firewall refused it, so the header visitors get is unknown |

## 1.x tags

1.x tags keep working after the upgrade. A 1.x tag queues its own commands and loads the generic tracker, so it does not read the Profile's bundle or its tag settings.

**Tags from 1.4 to 1.8** (except 1.7.4) load the tracker from `modules/base/js/owa.tracker-combined-min.js` or `modules/base/dist/owa.tracker.js`. OWA's `.htaccess` redirects both to `public/base/dist/owa.tracker.js`. When the tracker sees it was loaded from one of those two paths, it also loads the Profile's **features file** from:

```
<public_url>public/tracker/features/<site id>.js
```

The features file gives the old tag the Profile's behaviour features and the options they read:

| Included | |
|---|---|
| Features | `trackForms`, `trackScroll`, `trackSiteSearch`, `trackExceptions`, `trackRouteChanges`, each only if the Profile has it on |
| Options and commands | `scrollThresholds`, `downloadExtensions`, `setSearchQueryParams` |

Page views and clicks are not in it, because the old tag sends its own and a second `trackPageView` would count every page twice. Features added by other modules, such as page interaction recording, are not in it either: an old tag that wants one turns it on itself. Cookie and session options are not in it, because changing them after the first event would split the visitor's state. The features file is published with the bundle.

**Tags from 1.9 to 1.14** load `public/base/dist/owa.tracker.js` directly, so the tracker cannot tell them apart from a hand-written tag and they do not get the features file. They track what their own commands say. Replace them with the Profile's bundle tag to pick up its tag settings.

### Turning a Profile feature off for one page

To stop a feature on a page, whether the feature comes from the bundle or from the features file, set the `disabledFeatures` option before the tag. It takes a list of feature command names:

```js
owa_cmds.push(['setOption', 'disabledFeatures', ['trackScroll', 'trackForms']]);
```

The tracker skips any feature command named in the list. It has to be queued before the tag: the bundle queues its features after the page's commands, and the features file arrives later still, so the option is already set when they run. Set after a feature has started, it does not stop it.
