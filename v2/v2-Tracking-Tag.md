> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Home]].

Every Observation Profile that observes a website has its own **tracking bundle**: one static JavaScript file that holds the Profile's tracker settings and the tracker itself. The tag on your pages loads the bundle. A setting you change in OWA reaches your pages without pasting the tag again.

You manage the bundle on the Profile's **Tracking Tag** screen: you check its status, choose what it records and copy its tag there. See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]] for how Profiles relate to Properties.

## Adding the tag to your site

1. In **Settings**, under **Profiles**, choose the Profile. Its page opens on the **Tracking tag** tab (`index.php?owa_do=base.sitesInvocation&owa_siteId=<Profile ID>`).
2. Under **Add the tag to your pages**, copy the tag.
3. Paste it into the `<head>` of every page, once.
4. Visit one of the pages, then reload the Tracking Tag screen. The **Events** row reads **Last received** once the first event arrives.

The tag looks like this:

```html
<link rel="preconnect" href="https://analytics.example.com">
<link rel="dns-prefetch" href="https://analytics.example.com">
<!-- Start Open Web Analytics Tracker -->
<script>var owa_cmds = owa_cmds || [];</script>
<script async src="https://analytics.example.com/public/tracker/REPLACE_WITH_YOUR_SITE_ID.js"></script>
<!-- End Open Web Analytics Code -->
```

The URL uses the scheme and host of OWA's configured `public_url`.

![The Add the tag to your pages section](images/v2/tracking-tag-add-tag.png)

### Sending details from a page

To send what the tracker cannot see for itself, such as a content group, a signed-in user or a purchase, queue commands on `owa_cmds` before the tag:

```html
<script>
  var owa_cmds = owa_cmds || [];
  owa_cmds.push(['setContentGroup', 'Blog']);
</script>
```

See [[Javascript Tracker|v2-Javascript-Tracker]] for the commands.

### The classic tag

Under **Classic tag format** the screen also offers a classic tag. It sets `owa_baseUrl`, writes the Profile's settings into the page as `owa_cmds.push(...)` lines, and loads the generic tracker from `public/base/dist/owa.tracker.js`.

The classic tag carries the settings **as they were when you copied it**. It does not follow later changes on the Tracking Tag screen: copy it again, or edit your copy, after you change them. Use it to configure the tracker by hand or to build the tag into your site's own code.

## Status

The **Status** section at the top of the Tracking Tag screen shows whether the Profile is set up and receiving data.

![The Status section of a Profile's Tracking tag screen](images/v2/tracking-tag-status.png)

| Row | What it shows |
|---|---|
| **Profile ID** | The id the tag and the REST API identify this Profile by |
| **Events** | **Last received** *time ago*, or **None received yet.** when the Profile has never received an event |
| **Tracker** | The state of the Profile's bundle (below) and the URL it is served from |
| **Updates** | Whether browsers revalidate the bundle on each page view. See [Browser caching](#browser-caching-no-cache-is-required). Shown once a cache check has run |
| **Tracking** | One label per feature the saved settings turn on (below). **Nothing** when every feature is off |

| **Tracker** row | Meaning |
|---|---|
| **Published** *date and time* | The file on disk matches the Profile's current settings and the current tracker build |
| **Waiting to publish.** | The file is missing, or it does not match the current settings or tracker build. A save, or a new Profile, queues a publish, and the scheduler writes the file within a minute. If the row stays, check `php cli.php cmd=schedule-status` and `php cli.php cmd=jobs`, or run `php cli.php cmd=publish-trackers` as the cron user |
| **Not published: the tracker has not been built on this installation.** | The tracker build manifest (`modules/Base/build/owa.tracker.manifest.json`) is missing. A packaged release includes it. A git checkout needs the JavaScript build first (see [[Installation\|v2-Installation]]) |

The **Tracking** row's labels, and the tag setting that turns each one on:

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

## Tag settings

The settings under **Tracker Settings** decide what the Profile's tracker records, and are built into the bundle. Each group is collapsed until you open it. **Save and republish** saves them and queues the Profile's bundle; the scheduler writes it within a minute.

![The Tracker Settings section with the Scroll depth group open and one setting overridden](images/v2/tracking-tag-settings.png)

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
| `tracker_download_extensions` | `pdf, doc, docx, xls, xlsx, ppt, pptx, csv, txt, rtf, zip, gz, tar, rar, 7z, dmg, pkg, exe, mp3, wav, mp4, mov, avi, wmv, epub, mobi, key, pps, mpeg, mpg, mid, midi, wma` | text; a comma-separated list of file extensions, without the dot. | install, property, profile | database | **Download File Extensions** — A click on a link to a file with one of these extensions is a download. Separate them with commas. |

**Forms** — A visitor starting and submitting a form.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_forms` | `true` | boolean | install, property, profile | database | **Track Forms** — Sends an event when a visitor starts and when they submit a form. |

**Scroll depth** — How far down each page visitors get.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_scroll` | `true` | boolean | install, property, profile | database | **Track Scroll Depth** — Sends one event per page view the visitor scrolls, at the deepest scroll threshold reached. |
| `tracker_scroll_thresholds` | `25, 50, 75, 90` | text; a comma-separated list of percentages from 1 to 100. | install, property, profile | database | **Scroll Thresholds** — The scroll depths, in percent of the page, that a page view's deepest point is reported at. Separate them with commas. |

**Site search** — Searches made with your site’s own search box, read from the results page’s URL.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_site_search` | `true` | boolean | install, property, profile | database | **Track Site Search** — Sends a search event when a page’s URL carries one of the site search parameters. |
| `tracker_site_search_params` | `q, s, search, query, keyword` | text; a comma-separated list of URL parameter names. | install, property, profile | database | **Site Search Parameters** — The URL parameters that carry a search term on your site. Separate them with commas. |

**JavaScript errors** — Uncaught errors in your pages’ scripts.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_exceptions` | `true` | boolean | install, property, profile | database | **Track JavaScript Errors** — Sends an exception event for each uncaught JavaScript error on the page, once per page view for each message, source file and line. The browser's ResizeObserver loop notice is not sent. |

**Visits and cookies** — How long the tracker’s cookies hold a visit and a visitor together, and the domain they are set on.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_session_cookie_days` | `364` | integer; 0–400 | install, property, profile | database | **Session Cookie Lifetime (days)** — How long the session cookie, which carries a visitor’s session history, lasts after their last visit. 0 ends it when the browser closes. At most 400. |
| `tracker_visitor_cookie_days` | `364` | integer; 0–400 | install, property | database | **Visitor Cookie Lifetime (days)** — How long the visitor cookie lasts after a visitor’s last visit. **0 ends it when the browser closes**: every browser session is then a new visitor, so returning visitors and attribution across visits are mostly lost. At most 400, the longest a browser keeps a cookie. |
| `tracker_cookie_domain` | (empty) | text; a domain name, such as example.com. | install, property | database | **Tracker Cookie Domain** — The domain the tracker’s cookies are set on, such as example.com to share them across its subdomains. Empty uses the page’s own domain. |

**Privacy signals** — Browsers that ask not to be tracked, with Do Not Track or Global Privacy Control.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_honor_privacy_signals` | `true` | boolean | install, property, profile | database | **Honor Privacy Signals** — Leaves a browser that sends Do Not Track or Global Privacy Control untracked, and erases OWA’s cookies in it. Off, those browsers are tracked like any other. In some jurisdictions honoring Global Privacy Control is a legal requirement. |

**Page interaction recording** — Pointer movement, clicks and key presses, recorded so a visit can be played back.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `record` | `false` | boolean | install, property, profile | database | **Record Page Interactions** — Records pointer movement, clicks and key presses (never the keys) so a visit can be played back. |
| `sample_rate` | `100` | integer; 0–100 | install, property, profile | database | **Recording Sample Rate (%)** — The share of page loads recorded, from 0 to 100. |

<!-- END GENERATED: settings-tracking_tag -->

### Where each setting is set

A tag setting can be set for the whole installation, for a Property, or for a single Profile, as far as the setting allows. A Profile follows its Property's value, and a Property follows the installation's, until a value is set at the lower level.

| Level | Screen | Settings shown |
|---|---|---|
| Installation | **Settings** > **Server configuration** > **General** | Every tag setting |
| Property | The Property's **Details** screen, under **Settings** > **Property** | Every tag setting |
| Profile | The Profile's **Tracking tag** tab | Every tag setting except **Visitor Cookie Lifetime (days)** and **Tracker Cookie Domain** |

On the Property and Profile screens, each field shows the value it inherits and notes the level it comes from (**Currently set at the** *level* **level.**). Switch its **Override** on to set a value at this level, and off to go back to the inherited value.

Every Profile tracked on a page shares one visitor cookie. The visitor cookie lifetime and the cookie domain are set per Property or for the installation only.

The session length is not a tag setting. The bundle uses the installation's `session_length` setting (config file only, default 1800 seconds), the same session length reports are built with.

### Cookie lifetimes

The visitor cookie and the session cookie each take a lifetime in days, from 0 to 400, counted from the visitor's last visit. **0 days ends the cookie when the browser closes.** At 0 for the visitor cookie, every browser session is a new visitor, so returning visitors and attribution across visits are mostly lost.

In a hand-written tag, set the same lifetimes with the `stateStoreExpirations` option. `v` is the visitor cookie, `s` the session cookie:

```js
owa_cmds.push(['setOption', 'stateStoreExpirations', {v: 90, s: 30}]);
owa_cmds.push(['setOption', 'stateStoreExpirations', {v: 0, s: 0}]);   // both end with the browser
```

The tracker ignores a negative value or one that is not a whole number of days, and uses its default of 364 days.

### Cookie domain

When **Tracker Cookie Domain** is empty, the tracker sets its cookies on the page's own domain. Set a domain such as `example.com` to share the cookies across its subdomains. A visitor moving between `www.example.com` and `shop.example.com` is then one visitor.

A `setCookieDomain` the page queues before the bundle tag wins over the bundle's, and the bundle's is not applied. A value that is not a string is ignored, and the page's own domain is used.

### Page interaction recording

With the Domstream module active, the Tracker Settings section has a **Page interaction recording** group. When **Record Page Interactions** is on, the bundle includes the recorder's code and its sample rate, the percentage of page loads recorded. When it is off, the recorder's code is left out of the bundle.

## What a bundle holds

A Profile's bundle is served from:

```
<public_url>public/tracker/<Profile ID>.js
```

It is made of these parts, in this order:

| Part | What it is |
|---|---|
| Header | One comment line: `/* owa-bundle 1 config=<hash> build=<hash> */` |
| Preamble | The Profile's settings, as ordinary `owa_cmds` commands |
| Plugin chunks | The code of each optional feature the Profile turns on. The only one is page interaction recording, from the Domstream module |
| Core | `owa.tracker.js`, exactly as built |

The page makes no separate request for a plugin chunk.

The preamble uses **only public tracker commands**. A hand-written tag can do anything a bundle does. The preamble queues commands in three groups around the page's own:

1. **Options**: `setSiteId`, the session length, the cookie lifetimes, the cookie domain, the site search parameters, the scroll thresholds, the download extensions, and the `features` option, which lists the features the Profile turns on. A module adds its own options here, such as the recording sample rate.
2. **The page's own commands**, queued on `owa_cmds` before the tag.
3. **Hits**: `trackPageView` when **Track Page Views** is on, and a module's own commands, such as `trackDomStream`.

A page's `setPageTitle` or `setUserId` is in place before the page view is sent. Once the queue has run, the tracker starts each feature in the `features` option: clicks, forms, scroll depth, site search, JavaScript errors and route changes, as the Profile has them.

If the page queued its own `trackPageView`, for a custom URL or a single-page app, the bundle drops its own. If a tracker is already running on the page, the bundle pushes its commands to that tracker.

## How bundles are published

A bundle's header line holds a hash of the settings it was made from and a hash of the tracker build. A bundle is **current** when that line matches what OWA would write now. A saved setting, a new Profile, a changed `public_url` and a new OWA release each make it stale.

| What changed | What publishes |
|---|---|
| A Profile's settings, saved with **Save and republish** | One queued publish of that Profile's bundle |
| A new web Profile, or a Profile restored with its Property | One queued publish of its bundle |
| A Property saved on its **Details** screen, or tag settings saved for the installation | One queued publish of every Profile's bundle |
| A Profile deleted with **Delete Profile**, or a Property deleted | One queued publish of every Profile's bundle, which removes the deleted Profiles' bundles |
| A new OWA release with a new tracker build | The update (below) |
| Anything else, such as `OWA_PUBLIC_URL` changed in `owa-config.php`, or a rebuilt tracker on a development checkout | Run `php cli.php cmd=publish-trackers` |

Queued publishes run as jobs on the job queue, within a minute, and need the scheduler's cron entry. Several saves within the minute leave one job. Nothing on the admin screens or the REST API writes a bundle, on any server role. See [[Scheduled Jobs|v2-Scheduled-Jobs]].

### `cmd=publish-trackers`

```bash
php cli.php cmd=publish-trackers             # every bundle that is not current
php cli.php cmd=publish-trackers force=1     # every bundle
php cli.php cmd=publish-trackers site=<id>   # one Profile's
```

It prints how many bundles were published, already current, failed, or removed. A full run also removes the bundles of Profiles that were deleted or are no longer web streams. A run with nothing to do reads one line per Profile.

Bundles are written to `tracker/` in the public directory: `public/tracker/`, or under `OWA_PUBLIC_PATH` when it is set. Only the cron user writes it. See [[File System Permissions|v2-File-System-Permissions]].

### Applying a new release

A release whose tracker build differs from the one the installation was last updated with asks for its update to be applied, even when it changes no schema:

```bash
php cli.php cmd=core-update-schema
```

Run from the command line, the update republishes every bundle that is not current. Applied with **Apply updates** on the **Open Web Analytics Updater** screen, it queues one publish for the scheduler instead.

Until the update is applied, the admin screens open the updater instead. Tracking is unaffected.

### Tracker bundles on the System health screen

**Settings** > **Server configuration** > **System health** has a **Tracker bundles** section. It lists every web Profile's bundle as current, stale or not published, with the time it was published, and reports these findings:

| Finding | Meaning | What to run |
|---|---|---|
| **Not built** | The tracker has not been built, so no bundle can be published | `npm run build` |
| **Not current** | One or more Profiles have a bundle that is stale or not published. The finding says when a publish is already queued | `php cli.php cmd=publish-trackers`, unless a publish is queued |
| **Cached by browsers** | Bundles are served without a revalidation header | Fix the server configuration, below |
| **Cache header unknown** | The bundle's URL did not answer OWA's own request with the file | Check what answered the request |

## Browser caching: `no-cache` is required

A bundle keeps the same URL for its whole life. Without revalidation on every page view, a change can take hours or days to reach returning visitors. OWA's `.htaccess` sends this header for every `.js` file in `public/tracker/` and `public/base/dist/` requested without a `version=` parameter:

```
Cache-Control: no-cache
```

With `no-cache`, the browser asks the server on each page view whether its copy is current. An unchanged file answers `304 Not Modified`.

On Apache, this needs `mod_headers` and `AllowOverride` for OWA's directory. Without `mod_headers`, the `.htaccess` falls back to `mod_expires` with an expiry of 0 seconds. On another web server, configure the same header for those two directories yourself.

A run of `cmd=publish-trackers` that publishes a bundle, and any run more than a day after the last check, fetches one bundle from its public URL and records the `Cache-Control` header it was served with. The **Updates** row on the Tracking Tag screen shows the result:

| **Updates** row | Meaning |
|---|---|
| **Changes reach visitors on their next page view.** | The header is `no-cache` or `max-age=0` |
| **This server sends no revalidation header for the tracker** | Fix the server configuration as above |
| **The cache header could not be checked.** | The URL did not answer the server's own request with the file, for example because a firewall refused it, so the header visitors get is unknown |

## Turning a feature off for one page

To stop a feature on one page, set the `disabledFeatures` option before the tag. It takes a list of command names:

```js
owa_cmds.push(['setOption', 'disabledFeatures', ['trackScroll', 'trackForms']]);
```

The tracker skips any command named in the list, wherever it comes from: the Profile's bundle, the `features` option, or a tag you do not control, such as a CMS plugin's. Queue it before the tag. Set after a feature has started, it does not stop it.

To replace the whole list instead, set the `features` option before the tag. Under the bundle tag, the page's value wins:

```js
owa_cmds.push(['setOption', 'features', ['trackClicks']]);
```

## Changes from 1.x

- **1.x tags keep working.** They set `owa_baseUrl`, queue their own commands and load the generic tracker, so they do not read the Profile's bundle or its tag settings. The tracker starts its default features (the **yes** rows under [Status](#status)) with its default thresholds, download extensions, search parameters and cookies. To have a page follow the Profile's tag settings, replace its 1.x tag with the bundle tag.
- **Old tracker paths.** `modules/base/js/owa.tracker-combined-min.js` and `modules/base/dist/owa.tracker.js` are redirected to `public/base/dist/owa.tracker.js` with a 301 by OWA's `.htaccess`. On a web server that does not read `.htaccess`, add the same redirects; [[Technical Requirements|v2-Technical-Requirements#nginx]] has them for nginx.
- **First bundles.** `cmd=core-update-schema` writes the first bundle for every Profile. See [[Upgrading from 1.x|Upgrading-from-1.x]].
- **`cookiePersistence`.** Replace `setOption` `cookiePersistence` `false` with `stateStoreExpirations` `{v: 0, s: 0}`.
