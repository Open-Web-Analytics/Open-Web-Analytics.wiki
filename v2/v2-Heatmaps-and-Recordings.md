> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

A **heatmap** draws the clicks made on a page over the page itself. A **recording** replays one visit to a page: the pointer, scrolling, clicks and key presses. Both open your own page in a new window, and the OWA tracker on that page draws them.

| | Heatmap | Recording |
|---|---|---|
| Made from | The clicks the tracker sends while **Track Clicks** is on, as it is by default | What the recorder sends once **Record Page Interactions** is on. Off by default |
| Needs | Nothing more | The **Domstream** module |
| Opened from | The **Heatmap** row action | The **Recordings** report, or the **Recordings** row action |

## Heatmaps

Choose **Heatmap** in a page's **Actions** [[menu|v2-Reports#row-actions]]. The heatmap draws the clicks made in the report's date range.

| Table grouped by | Opens | Draws |
|---|---|---|
| **Page Path** | The path with no query string | The clicks of every query string of the path |
| **Page Path + Query String** | That exact address | Only that address's clicks |

The page must carry this installation's tracking tag and be on the domain of one of the Property's Observation Profiles, or a subdomain of it; `www.example.com` and `example.com` count as the same domain. The page fetches its clicks for five minutes after you choose **Heatmap**. A saved address of the opened page does not work: choose **Heatmap** again.

![A heatmap over a store's Tents page, with the Stats panel open](images/v2/heatmaps-and-recordings/heatmap.png)

The page is covered by a grey layer, with each click drawn as a coloured spot where it landed; the more clicks, the hotter the spot.

**Stats**, in the panel, counts what was drawn:

| Line | Counts |
|---|---|
| **Clicks** | Every click fetched |
| **Drawn** | Clicks drawn on the page |
| **Elements clicked** | The different elements the clicks landed on |
| **Elements found on this page** | Those of them found on the page as it is now |
| **Not drawn: element not on this page** | Clicks on an element the page no longer has, or one with no size at this window width |
| **Not drawn: recorded at another window width** | Clicks with no element, made in a window of another width |
| **Not drawn: outside the page** | Clicks whose position falls outside the page |
| **Not drawn: no position recorded** | Clicks with neither an element nor a position |

A **Not drawn** line appears only when it counts something. New clicks appear after the [[next build of the Property's cube|v2-Reports#data-as-of]].

## Recordings

### Turning Recording On

1. Activate the **Domstream** module on **Settings → Server configuration → Modules**, or with `php cli.php cmd=activate module=domstream`. See [[Command Line Interface|v2-Command-Line-Interface#activate]].
2. On the Observation Profile's **Tracking tag** tab, turn on **Record Page Interactions**, in the **Page interaction recording** group, and choose **Save and republish**. It can also be turned on for the [[whole installation or a Property|v2-Settings#how-a-value-is-inherited]].
3. Optionally, lower **Recording Sample Rate (%)**, the share of page loads recorded, at random. It is 100 unless you change it; 0 records nothing.

On a tag you write yourself, and to keep one page from being recorded, see [[Tracking Tag|v2-Tracking-Tag#page-interaction-recording]] and [[Javascript Tracker|v2-Javascript-Tracker#trackdomstream]].

### What Is Recorded

A recording is one page load; a new page load starts a new one. It stops after 30 minutes unless the tracker is set otherwise. It holds:

- the pointer's movements, at most ten a second;
- how far down the page is scrolled;
- each click: where on the page, and the tag, `id` and `name` of the element clicked;
- each key press: the tag, `id` and `name` of the field that had the focus;
- the page's address, the window's size, and the visit it belongs to.

**Not recorded:** which key was pressed or any text typed; anything in a password field; a modifier key, such as Shift, pressed on its own; form values; the page's content; horizontal scrolling. URL parameters removed by **URL Parameters** are removed from a recording's address too.

Recordings are [[kept|v2-Data-Retention#the-retention-windows]] for **Keep event data (months)**.

### The Recordings Report

**Content → Recordings** is in the navigation while the Domstream module is active. It lists the Property's recordings in the date range, newest first, 50 to a page.

![The Recordings report: eight recordings of two pages](images/v2/heatmaps-and-recordings/recordings.png)

| Column or control | What it shows or does |
|---|---|
| **Filter** | [[Selects visits by any dimension or metric\|v2-Reports#the-table]]; the report lists the recordings made during them |
| The count | How many recordings match |
| **Recorded** | When the recording started |
| **Page** | The page recorded |
| **Length** | From the start of the recording to the last thing recorded, as h:mm:ss |
| **Clicks**, **Key Presses** | How many were recorded |
| **Events** | Everything recorded: movements, scrolls, clicks and key presses |
| **Play** | Opens the player. Offered for a page on the domain of the recording's Observation Profile, or a subdomain of it |

The **Recordings** row action opens the report filtered to that row's page, titled **Recordings:** and the path.

### Playing a Recording

**Play** opens the page in a new window, at the size of the window it was recorded in, with the player on it. As for a heatmap, the page must carry this installation's tag, and it fetches the recording for five minutes after you choose **Play**.

![The player replaying a visit to a product page: the pointer, a click marker and the notice naming the button clicked](images/v2/heatmaps-and-recordings/player.png)

| Control | What it does |
|---|---|
| **Play** | Starts, or carries on after **Pause**. After the end, starts again from the beginning |
| **Pause** | Stops where it is |
| **Hide**, or the logo | Folds the panel into a tab in the same corner. The tab (**Show the player**) opens it again |
| The status line | **Ready.** once the recording is fetched, then what is playing, then **Finished.** |

| Recorded | Played as |
|---|---|
| Pointer movement | A cursor drawn on the page |
| Scroll | The window scrolls |
| Click | A marker where the click was, and a notice naming the element clicked |
| Key press | The field is briefly highlighted, when the page still has it |

Samples play at the pace they were recorded, except that a pause longer than two seconds plays as two seconds. The player replays over the page as it is now: if the page has changed since the visit, positions may not match what the visitor saw.

## Privacy

A browser that sends [[Do Not Track or Global Privacy Control|v2-Privacy]] is not tracked or recorded while **Honor Privacy Signals** is on.

A recording does not carry a consent state. To record only after a visitor consents, leave **Record Page Interactions** off and [[start the recorder|v2-Javascript-Tracker#trackdomstream]] with `trackDomStream` once they do.

## Troubleshooting

| Problem | Cause, and what to do |
|---|---|
| The heatmap draws nothing | The page does not load this installation's [[tag\|v2-Tracking-Tag]]: add it. Or the page was opened more than five minutes ago, or from a saved address: choose **Heatmap** again. Or **Track Clicks** is off, or the page's own tag leaves out `trackClicks` |
| **Stats** shows clicks, but **Drawn** is low | Read the **Not drawn** lines: the page has changed since the clicks were made, or they have no element and your window is another width |
| The newest clicks are missing | They arrived after the last cube build. Wait for the next one |
| A recording is missing | The Domstream module is not active; **Record Page Interactions** is off for the Profile, or the tag was not republished; the page load fell outside the sample rate; the visitor's browser sends a privacy signal; the page's tag turns `trackDomStream` off; or the date range or a filter leaves it out. Refused recordings are written to the [[error log\|v2-Troubleshooting#the-error-log]] as `domstream: chunk refused` |
| No **Play** link | The recorded page is not on the Profile's domain or a subdomain of it |
| The player opens and does not play | The page was opened more than five minutes ago, or from a saved address: choose **Play** again. Or nothing of the recording was stored |
| The recording cannot be played at all | Its page is no longer on its Profile's domain, for example after the Profile's domain changed or the Profile was deleted |

## Things to Keep in Mind

### Where a Click Is Drawn

Each click is recorded with the element it landed on and where in that element's box. The heatmap draws it at the same spot of the same element, whatever the width of your window: a click in the middle of a button on a phone is drawn in the middle of that button on a desktop. The heatmap is drawn again when you resize the window.

### After a Page Changes

The heatmap finds an element by its place in the page, counted from the nearest element around it that has an `id`. When the layout changes, clicks made before the change on elements that have moved are not found, and **Stats** counts them under **Not drawn: element not on this page**. A change inside an element that has an `id` affects only the clicks inside that element. An `id` that a script makes up on each page load is not used.

### Clicks Without an Element

A click recorded without its element is drawn at its position on the page, and only when your window is within 24 pixels of the width it was made in. **Stats** counts the others under **Not drawn: recorded at another window width**.

### Recordings Are a Sample

Below 100, **Recording Sample Rate (%)** picks the page loads to record at random: at 25, about one page load in four. The **Recordings** report then lists a share of the page loads, not every visit. Heatmaps are not sampled: they draw every click recorded in the date range.

## Roles and Permissions

| To | Who |
|---|---|
| Open a heatmap, the **Recordings** report or the player | Anyone who can view reports on the Property |
| Activate the Domstream module | Administrators |
| Turn recording on in a tag's settings | Administrators |

The roles are on [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

- Recordings made by 1.x are not migrated. They stay in their 1.x table until you [[drop the 1.x tables|Upgrading-from-1.x#dropping-the-1x-tables]].
- Clicks migrated from 1.x have no recorded element. The heatmap draws them at their page position, in a window of about the width they were made in.
