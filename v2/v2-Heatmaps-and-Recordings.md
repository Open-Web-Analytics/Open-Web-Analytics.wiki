> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

OWA draws two things over your own pages:

- A **heatmap** draws the clicks made on a page over the page itself. It is built from the `click` events the tracker sends, and needs no extra module.
- A **recording** (page interaction recording) replays one page load: the pointer, scrolling, clicks and key presses. It is made from `domstream` events, which the tracker sends once recording is started on the page, and which only the **Domstream** module stores.

Both open your page in a new window, and the OWA tracker on that page draws them.

| | Heatmap | Recording |
|---|---|---|
| Made from | `click` events | `domstream` events |
| Module | Base | Domstream |
| Turned on by | **Track Clicks** (`tracker_clicks`), on by default | **Record Page Interactions** (`record`), off by default |
| Opened from | The **Heatmap** row action | The **Recordings** report, or the **Recordings** row action |
| Read from | The Property's reporting cube | `owa_domstream_chunk` and `owa_domstream_payload` |
| Capability | `view_reports` on the Property | `view_reports` on the Property |

## Heatmaps

### What a heatmap needs

- **Track Clicks** on for the Profile. It is in the **Clicks and downloads** group of the tag settings; see [[Tracking Tag|v2-Tracking-Tag#tag-settings]]. A page that sets its own `features` list must include `trackClicks`.
- The page carries the OWA tracking tag of this install. The tracker draws the overlay; a page without it opens with nothing drawn.
- The page is served from the domain of one of the Property's live web Profiles, or a subdomain of it. `www.example.com` and `example.com` count as the same domain. The port is not compared.
- The clicks are in the reporting cube. New clicks appear after the next cube build; see [[Reports|v2-Reports#data-as-of]].

### Opening a heatmap

Open the **Actions** menu on a row of the **Pages** report, the **Pages** card of **Content Overview** or the **Top Content** card of the **Dashboard**, and choose **Heatmap**. See [[Reports|v2-Reports#row-actions]].

| Table grouped by | Opens | Draws |
|---|---|---|
| **Page Path** | The path with no query string | The clicks of every query string of the path |
| **Page Path + Query String** | That exact URL | Only that URL's clicks |

The clicks drawn are those in the report's date range. Choosing **Heatmap** makes a token that lets the page fetch its click data for **five minutes**, and opens the page with it. A saved address of the opened page stops working; choose **Heatmap** again. How the page and its host are chosen is on [[Reports|v2-Reports#the-heatmap]].

### What the overlay shows

The page is covered by a grey layer, with each click drawn as a coloured spot. Spots where more clicks landed are hotter. The map is drawn again when you resize the window and after the page finishes loading.

A click is drawn on the element it landed on, at the same point inside the element, wherever that element sits in your window. A click with no recorded element is drawn at its page position, and only when the window it was made in was within 24 pixels of the width of yours.

**Stats** in the panel lists:

| Line | Counts |
|---|---|
| **Clicks** | Every click fetched |
| **Drawn** | Clicks drawn on the page |
| **Elements clicked** | The distinct elements the clicks landed on |
| **Elements found on this page** | Those of them found on the page as it is now |
| **Not drawn: element not on this page** | Clicks on an element the page no longer has, or one with no size at this window width |
| **Not drawn: recorded at another window width** | Clicks with no element, made in a window of another width |
| **Not drawn: outside the page** | Clicks whose position falls outside the page |
| **Not drawn: no position recorded** | Clicks with neither an element nor a position |

A **Not drawn** line appears only when it counts something.

While a heatmap is open, the tracker on that page sends nothing. See [[Overlays in your own browser|v2-Heatmaps-and-Recordings#overlays-in-your-own-browser]].

## Recordings

### Turning recording on

1. Activate the **Domstream** module on **Settings → Server configuration → Modules**, or with `php cli.php cmd=activate module=domstream`. Activating creates its tables. See [[Command Line Interface|v2-Command-Line-Interface#activate]].
2. Turn on **Record Page Interactions** in the **Page interaction recording** group of the Profile's tag settings, and choose **Save and republish**. The setting can also be set for the whole install or a Property; see [[Settings|v2-Settings#how-a-value-is-inherited]].
3. Optionally, lower **Recording Sample Rate (%)**, the share of page loads recorded.

| Setting | Default | What it does |
|---|---|---|
| **Record Page Interactions** (`record`) | off | Adds the recorder to the Profile's bundle and starts it with `trackDomStream` |
| **Recording Sample Rate (%)** (`sample_rate`) | `100` | Sets `setDomstreamSampleRate` in the bundle. Each page load is recorded or not by chance, at this rate. `0` records nothing |

Both are listed under [[Settings|v2-Settings#domstream]]. How the bundle carries them is on [[Tracking Tag|v2-Tracking-Tag#page-interaction-recording]].

On a tag you write yourself, queue the commands:

```javascript
owa_cmds.push(['setDomstreamSampleRate', 25]);
owa_cmds.push(['trackDomStream']);
```

A sample rate that is not a number, such as `'25%'`, records nothing. A rate below 0 is 0, and one above 100 is 100.

To keep one page from being recorded, add `trackDomStream` to `disabledFeatures` before the tag:

```javascript
owa_cmds.push(['setOption', 'disabledFeatures', ['trackDomStream']]);
```

The recorder's other options, such as how often it sends and how long it records, are the `domstream*` options on [[Javascript Tracker|v2-Javascript-Tracker#options]]. The commands are [[`trackDomStream`|v2-Javascript-Tracker#trackdomstream]] and [[`setDomstreamSampleRate`|v2-Javascript-Tracker#setdomstreamsamplerate]].

### What is recorded

A recording is one page load. A new page load starts a new recording. Each recording holds a list of samples:

| Sample | Holds |
|---|---|
| Pointer movement | The mouse position on the page, at most once every `domstreamMoveInterval` milliseconds (100 by default) |
| Scroll | How far down the page is scrolled |
| Click | The position on the page, and the tag, `id` and `name` of the element clicked |
| Key press | The tag, `id` and `name` of the element that had focus |

Each sample also holds the time since the one before it. The recording also stores the page's URL, the window's width and height, and the visit and visitor it belongs to.

**Not recorded:**

- which key was pressed, or any text typed;
- anything at all in a password field;
- a modifier key pressed on its own, such as Shift or Control;
- form values, and the page's content: a recording holds no copy of the page;
- horizontal scrolling.

An element's tag, `id` and `name` are cut to 255 characters. URL parameters listed in **URL Parameters** (`query_string_filters`) are removed from the stored URL, as they are from every page URL.

### How a recording is sent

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

### The Recordings report

**Recordings** is under **Content** in the navigation while the Domstream module is active. It lists the Property's recordings in the header's date range, newest first, 50 to a page, with the total at the right of the control bar.

| Column | Shows |
|---|---|
| **Recorded** | When the recording's first chunk arrived |
| **Page** | The URL of the page recorded |
| **Length** | From the start of the recording to its last sample, as h:mm:ss |
| **Clicks** | Clicks recorded |
| **Key Presses** | Key presses recorded |
| **Events** | Samples of every kind |
| (unlabelled) | **Play**, which opens the player |

The filters above the table select visits by any dimension or metric, and the report lists the recordings made during them. See [[Reports|v2-Reports#the-field-chooser]].

The **Recordings** row action, on the same tables as **Heatmap**, opens the report filtered to that row's page path, titled **Recordings:** and the path.

With nothing to list, the report says **There are no recordings for this period.**

### Playing a recording

Choose **Play** on a row. The page opens in a new window, sized to the window the recording was made in, and the player starts on it.

**Play** is offered only for a page served over `http` or `https` from the domain of the recording's Profile or a subdomain of it, while the Profile is live. Choosing **Play** makes a token that lets the page fetch the recording for **five minutes**, and opens the page with it. A saved address of the opened page stops working; choose **Play** again.

The player's panel has **Play**, **Pause** and **Hide**, and a status line. The status line reads `...` while the recording is fetched, then:

| Status line | Means |
|---|---|
| **Ready.** | The recording was fetched |
| **This recording has no samples.** | The recording was fetched, and holds no samples |
| **The recording could not be loaded.** | The fetch was refused or failed |

**Hide**, or the logo, folds the panel into a tab in the same corner; the tab opens it again. **Pause** stops where it is, and **Play** continues from there. **Play** after the end starts again from the beginning.

| Sample | What the player does |
|---|---|
| Pointer movement | Moves a cursor drawn on the page |
| Scroll | Scrolls the window |
| Click | Leaves a marker at the click's position, and shows a notice naming the element clicked |
| Key press | Briefly highlights the field, when the page has an element with that `id`, or that tag and `name` |

Samples play at the pace they were recorded, except that a pause longer than two seconds plays as two seconds.

The player replays the samples over the page as it is now. If the page has changed since the recording, positions may not match what the visitor saw.

While the player is open, the tracker on that page sends nothing. See [[Overlays in your own browser|v2-Heatmaps-and-Recordings#overlays-in-your-own-browser]].

The **Play** link opens `domstream.playerLauncher` on OWA, with the recording's `siteId` and `recording_id`. It needs `view_reports` on the Property. A recording it cannot open shows **This recording cannot be played.**

## Storage and retention

| Table | Holds |
|---|---|
| `owa_domstream_chunk` | One row per chunk: the Profile, recording, chunk number, visitor, session, the page view it belongs to, the page URL and path, when it arrived, where it falls in the recording, its counts of samples, clicks and key presses, the window size, and the compressed size of its samples |
| `owa_domstream_payload` | The chunk's samples, compressed |

Both are partitioned by day (`yyyymmdd`), as `owa_event_raw` is, and listed under [[Data Model|v2-Data-Model#other-tables]].

Recordings are kept for **Keep event data (months)** (`raw_retention_months`), and the daily `rotate-partitions` job deletes those outside it. With the setting blank, nothing is deleted. See [[Data Retention|v2-Data-Retention#the-retention-windows]].

Deactivating the Domstream module keeps its tables.

The player reads a recording through `GET domstream/v1/domstreams`, with `siteId` and `recording_id`: its first 50,000 samples. A script can read it with an application password. See [[REST API|v2-REST-API#get-domstreamv1domstreams]].

## Privacy

A browser that sends Do Not Track or Global Privacy Control is not tracked or recorded while **Honor Privacy Signals** is on. See [[Privacy|v2-Privacy]] and [[Javascript Tracker|v2-Javascript-Tracker#browsers-that-are-not-tracked]].

A recording does not carry a consent state. To record only after a visitor consents, leave **Record Page Interactions** off and queue `trackDomStream` once they do.

### Overlays in your own browser

A heatmap or the player opens in any browser, and the page it opens on sends no tracking event:

| Your browser | Overlay | Tracking events sent | OWA cookies |
|---|---|---|---|
| Sends no signal | Opens | None | Kept |
| Sends Do Not Track or Global Privacy Control | Opens | None | Erased |
| Under automation | Opens | None | Kept |

An overlay link is a page address with `#owa_overlay.` in it. On a page opened without one, a browser that sends a signal or is under automation runs no tracker command.

## Troubleshooting

### The heatmap draws nothing

| Cause | What to do |
|---|---|
| The page does not load this install's tracker | Add the tag. See [[Tracking Tag\|v2-Tracking-Tag]] |
| The page was opened more than five minutes ago, or from a saved address | Choose **Heatmap** again |
| No clicks are tracked | Check **Track Clicks**, and that the page's own `features` or `disabledFeatures` do not leave out `trackClicks` |
| The clicks are newer than the last cube build | Wait for the next build. See [[Reports\|v2-Reports#data-as-of]] |
| **Stats** shows clicks, but **Drawn** is low | Read the **Not drawn** lines. The page has changed since the clicks were made, or they have no element and your window is another width |

### A recording is missing

| Cause | What to do |
|---|---|
| The Domstream module is not active | Activate it |
| **Record Page Interactions** is off for the Profile, or the bundle was not republished | Turn it on and choose **Save and republish** |
| The page load was outside the sample rate | Raise **Recording Sample Rate (%)** |
| The visitor's browser sends a privacy signal | Not recorded |
| The page sets `disabledFeatures` with `trackDomStream` | Remove it there |
| Chunks were refused | Look in the error log for `domstream: chunk refused`. See [[Troubleshooting\|v2-Troubleshooting#the-error-log]] |
| The report's date range or filter leaves it out | Widen the range, or remove the filter |

### Play is missing or does nothing

| Cause | What to do |
|---|---|
| No **Play** link | The page URL is not on the Profile's domain or a subdomain of it |
| **This recording cannot be played.** | The recording is not on that Profile, or its page is not on a live web Profile's domain or a subdomain of it |
| No player on the page | The page does not load this install's tracker |
| **The recording could not be loaded.** | The page was opened more than five minutes ago, or from a saved address. Choose **Play** again |
| **This recording has no samples.** | The recording's chunks were not stored |

## Changes from 1.x

- Recordings made by 1.x, in `owa_domstream`, are not migrated. They stay in that table until you drop the 1.x tables. See [[Upgrading from 1.x|Upgrading-from-1.x#dropping-the-1x-tables]].
- Clicks migrated from 1.x have no recorded element. The heatmap draws them at their page position, in a window of about the width they were made in.
