> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Home]].

Each Observation Profile that observes a website has its own tracking tag. The tag loads the Profile's tracker with the settings on its **Tracking tag** screen, so a saved change reaches your pages without pasting the tag again.

To open the screen, choose the Profile under **Profiles** in **Settings**. Its page opens on the **Tracking tag** tab. See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]] for how Profiles relate to Properties.

![A Profile's Tracking tag screen, with its Status and the top of Tracker Settings](images/v2/tracking-tag/screen.png)

## Adding the tag to your site

1. Under **Add the tag to your pages**, at the bottom of the screen, copy the tag.
2. Paste it into the `<head>` of every page, once.
3. Visit one of the pages, then reload the screen. The **Events** row under **Status** shows when the first event arrived.

The tag looks like this, with your OWA server's address:

```html
<link rel="preconnect" href="https://analytics.example.com">
<link rel="dns-prefetch" href="https://analytics.example.com">
<!-- Start Open Web Analytics Tracker -->
<script>var owa_cmds = owa_cmds || [];</script>
<script async src="https://analytics.example.com/public/tracker/REPLACE_WITH_YOUR_SITE_ID.js"></script>
<!-- End Open Web Analytics Code -->
```

To send what the tracker cannot see for itself, such as the section of the site a page belongs to, who is signed in, or a purchase, a page adds commands before the tag. See [[Javascript Tracker|v2-Javascript-Tracker]].

### The classic tag

**Classic tag format**, under the tag, opens a second tag. It writes the Profile's settings into the page, as they are when you copy it, for configuring the tracker by hand or building it into a site's own code. It does not follow later changes on this screen: copy it again, or edit your copy, after changing the settings.

## Status

| Row | What it shows |
|---|---|
| **Profile ID** | What the tag and the API identify this Profile by |
| **Events** | When the Profile last received an event, or **None received yet.** |
| **Tracker** | Whether the Profile's tracker is published, and the address it is served from |
| **Updates** | Whether browsers fetch a changed tracker on their next page view. Shown once the server has checked |
| **Tracking** | What the tracker records, as saved in **Tracker Settings**: **Page views**, **Clicks**, **Forms** and so on |

| **Tracker** row | Means |
|---|---|
| **Published** *date and time* | The tracker on your pages has the current settings |
| **Waiting to publish.** | A saved change is waiting for the scheduler, which publishes it within a minute. If it stays, see [How bundles are published](#how-bundles-are-published) |
| **Not published: the tracker has not been built on this installation.** | See [[Troubleshooting\|v2-Troubleshooting]] |

| **Updates** row | Means |
|---|---|
| **Changes reach visitors on their next page view.** | Browsers check for a changed tracker on each page view |
| **This server sends no revalidation header for the tracker** | A change can take hours or days to reach returning visitors. The server needs the `Cache-Control: no-cache` header described on [[Technical Requirements\|v2-Technical-Requirements]] |
| **The cache header could not be checked.** | The tracker's address did not answer the server's own request with the file. The header visitors get is unknown |

## Tag settings

The groups under **Tracker Settings** decide what the Profile's tracker records. Each is closed until you open it.

![The Scroll depth group open, with Scroll Thresholds overridden for this Profile](images/v2/tracking-tag/settings.png)

| Control | What it does |
|---|---|
| A group's heading | Opens or closes the group |
| The value shown beside a setting | The value this Profile follows, and the level it is set at, such as **Set at the install level.** |
| **Override** | Sets the value for this Profile alone. Off again, the Profile follows the inherited value. See [[Settings\|v2-Settings#how-a-value-is-inherited]] |
| **Save and republish** | Saves the settings. The scheduler publishes the Profile's tracker within a minute |

<!-- BEGIN GENERATED: settings-tracking_tag -->

**Page views** — When the tracker sends a page view, and what identifies the page.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_page_views` | `true` | boolean | install, property, profile | database | **Track Page Views** — Sends a page view when the page loads. |
| `tracker_route_changes` | `false` | boolean | install, property, profile | database | **Track Route Changes** — For single-page applications: sends a page view when the URL changes without a page load. |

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
| `tracker_scroll` | `true` | boolean | install, property, profile | database | **Track Scroll Depth** — Sends an event when the visitor scrolls a page, at the deepest scroll threshold reached, and another if they return to the page and scroll further. |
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
| `tracker_visitor_cookie_days` | `364` | integer; 0–400 | install, property | database | **Visitor Cookie Lifetime (days)** — How long the visitor cookie lasts after a visitor’s last visit. **0 ends it when the browser closes**, and each browser session then counts as a new visitor. At most 400. |
| `tracker_cookie_domain` | (empty) | text; a domain name, such as example.com. | install, property | database | **Tracker Cookie Domain** — The domain the tracker’s cookies are set on, such as example.com to share them across its subdomains. Empty uses the page’s own domain. |

**Privacy signals** — Browsers that ask not to be tracked, with Do Not Track or Global Privacy Control.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `tracker_honor_privacy_signals` | `true` | boolean | install, property, profile | database | **Honor Privacy Signals** — Leaves a browser that sends Do Not Track or Global Privacy Control untracked, and erases OWA’s cookies in it. Off, those browsers are tracked like any other. |

**Page interaction recording** — Pointer movement, clicks and key presses, recorded so a visit can be played back.

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `record` | `false` | boolean | install, property, profile | database | **Record Page Interactions** — Records pointer movement, clicks and key presses (never the keys) so a visit can be played back. |
| `sample_rate` | `100` | integer; 0–100 | install, property, profile | database | **Recording Sample Rate (%)** — The share of page loads recorded, from 0 to 100. |

<!-- END GENERATED: settings-tracking_tag -->

### Where each setting is set

A tag setting can be set for the whole installation, for a Property, or for one Profile. A Profile follows its Property's value, and a Property follows the installation's, until a value is set at the lower level.

| Level | Screen | Settings shown |
|---|---|---|
| Installation | **Settings** > **Server configuration** > **General** | Every tag setting |
| Property | **Settings** > **Property** > **Details** | Every tag setting |
| Profile | The Profile's **Tracking tag** tab | Every tag setting except **Visitor Cookie Lifetime (days)** and **Tracker Cookie Domain** |

The visitor cookie is shared by every Profile tracked on a page. Its lifetime and domain are set per Property or for the installation.

### Cookie lifetimes

**Session Cookie Lifetime (days)** and **Visitor Cookie Lifetime (days)** take 0 to 400 days, counted from the visitor's last visit. **0 ends the cookie when the browser closes.** At 0 for the visitor cookie, every browser session is a new visitor, and returning visitors and [[attribution|v2-Channels-and-Attribution#three-ways-to-credit-a-visit]] across visits are mostly lost.

### Cookie domain

**Tracker Cookie Domain** empty sets the tracker's cookies on the page's own domain. Set a domain such as `example.com` to share them across its subdomains: a visitor moving between `www.example.com` and `shop.example.com` is then one visitor.

### Page interaction recording

With the Domstream module active, **Tracker Settings** has a **Page interaction recording** group. **Record Page Interactions** adds the recorder to the tracker, and **Recording Sample Rate (%)** sets the share of page loads it records. See [[Heatmaps and Recordings|v2-Heatmaps-and-Recordings]].

## How bundles are published

A Profile's tracker is a file OWA writes for it, its tracking bundle, under `public/tracker/`. The scheduler writes it within a minute of a change. This needs the scheduler's cron entry; see [[Scheduled Jobs|v2-Scheduled-Jobs]].

| What changed | What is published |
|---|---|
| A Profile's tag settings, saved with **Save and republish** | That Profile's tracker |
| A new Profile | Its tracker |
| A Property saved on its **Details** screen, or tag settings saved for the installation | Every Profile's tracker |
| A Profile or a Property deleted | Every Profile's tracker. The deleted Profiles' trackers are removed |
| A new OWA release | Every tracker, when its update is applied with `php cli.php cmd=core-update-schema` or **Apply updates** |
| Anything else, such as `OWA_PUBLIC_URL` in `owa-config.php` | Run `php cli.php cmd=publish-trackers` |

`publish-trackers` and its options are on [[Command Line Interface|v2-Command-Line-Interface#publish-trackers]]. **Settings** > **Server configuration** > **System health** lists every Profile's bundle under **Tracker bundles**, as current or not.

A page can turn off one of the Profile's features for itself, or replace the list of features, with the tracker's `disabledFeatures` and `features` options. See [[Javascript Tracker|v2-Javascript-Tracker]].

## Roles and Permissions

| To | Who |
|---|---|
| Open a Profile's **Tracking tag** screen, change its settings and copy its tag | Administrators, on the Properties they can access |

See [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

- **1.x tags keep working.** They load the generic tracker with their own commands and do not follow the Profile's tag settings. To have a page follow them, replace its 1.x tag with the tag on the **Tracking tag** screen.
- **Old tracker paths.** `modules/base/js/owa.tracker-combined-min.js` and `modules/base/dist/owa.tracker.js` are redirected to `public/base/dist/owa.tracker.js` by OWA's `.htaccess`. On a web server that does not read `.htaccess`, add the same redirects; [[Technical Requirements|v2-Technical-Requirements#nginx]] has them for nginx.
- **First trackers.** `cmd=core-update-schema` publishes a tracker for every Profile. See [[Upgrading from 1.x|Upgrading-from-1.x]].
- **`cookiePersistence`.** Replace `setOption` `cookiePersistence` `false` with `stateStoreExpirations` `{v: 0, s: 0}`.
