> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

The Realtime report shows what is happening on a Property's website now: the visitors active in the last 30 minutes, what they are looking at and doing, and where they came from. Open it with **Realtime** in the navigation rail.

![The Realtime report](images/v2/realtime/realtime.png)

The report refreshes itself every 15 seconds while its browser tab is in view, and pauses while the tab is hidden. It covers every Observation Profile of the Property. It has no date range: its period is always the last 30 minutes.

## The Cards

| Card | Shows |
|---|---|
| **Active users, last 30 minutes** | The number of visitors who sent any event in the last 30 minutes: a page view, a click, a scroll, a form submission or any other |
| **Last 5 minutes** | The same count for the last five minutes |
| **Active users per minute** | One bar per minute, oldest on the left. The last bar is the current minute so far, and grows until the minute ends. Hover over a bar for its count and how many minutes ago it was |
| **First user source** | How the active visitors first came to the site: **Source**, **Medium** and **Campaign**, with the number of **Users** for each. Up to 10 rows |
| **Pages** | The pages being viewed, by title, with their **Views** and **Users**. Up to 10 pages, most viewed first |
| **Event count** | The events recorded, by name, with their **Count**. Up to 10 events, most frequent first |
| **Goal completions** | The goal events recorded, in total and per goal. See [[Goals\|v2-Goals]] |
| **Countries** | A map shaded by the number of active visitors in each country, and a table of the countries |
| **Devices** | The active visitors by device type |
| **Recent events** | The 20 latest events: the time, the event, the page and the visitor's city and country |

A card with nothing to show says **None in the last 30 minutes**. A value the event did not carry, such as a campaign on a visit that had none, shows as **(not set)**.

## One Visitor's Events

Select an event under **Recent events** to see every event of that visitor in the last 30 minutes, newest first, up to 100. **← Back to the overview** returns to the cards.

## Things to Keep in Mind

### Active Users

A visitor counts as active for 30 minutes after their latest event, whatever the event. A visitor who opened a page 20 minutes ago and has done nothing since is still counted; one who has a page open in a background tab and sends no events drops out after 30 minutes.

A visitor is counted once in the total, but in every minute they sent an event. Someone who viewed a page at 10:01 and another at 10:04 appears in both bars. The bars therefore usually add up to more than **Active users, last 30 minutes**.

### Events per Page View

Opening a page records more than one event. Every page records a **page_view**. The first page of a visit also records **session_start**, and a visitor's first page ever also records **first_visit**. Pages that track scrolling, clicks, downloads or forms add those events as the visitor uses the page. **Event count** therefore grows faster than **Views**.

### First User Source

**First user source** describes how each active visitor arrived the first time they were seen, which may be days or months ago, not how they arrived today. It is shown as it was collected: the campaign's source when the visit was tagged, otherwise the site the visitor came from. A visitor with no recorded first visit is counted under **(unknown)**.

Realtime does not show channels such as **Organic Search** or **Email**. Channels are worked out when reports are built; see [[Channels and Attribution|v2-Channels-and-Attribution]].

### Countries

Countries need the [[MaxMind GeoIP|v2-MaxMind-GeoIP]] module. Without it the map stays empty and the card says **No locations: they need the MaxMind GeoIP module.**

### What Is Not Here

Realtime shows the events OWA records, so it leaves out what the reports leave out: visitors whose browser sends Do Not Track or Global Privacy Control while **Honor Privacy Signals** is on, excluded IP addresses, and requests blocked as spam. See [[Privacy|v2-Privacy]] and [[Spam Detection|v2-Spam-Detection]].

### No Data

An empty report usually means no one has visited in the last 30 minutes. If you expect visitors, check the **Status** on the Profile's [[Tracking Tag|v2-Tracking-Tag#status]] screen, which shows when its last event arrived.

On an installation that queues incoming events, the report says **This install queues incoming events, so they appear here when the queue is processed.** Events then appear once the scheduled job has processed them, usually within a minute or two.

### A Long-Open Report

After a report has been open for several hours, it stops refreshing and says **This view has been open a long time. Reload the page to continue.** Reload the page to start it again. **Could not refresh. Trying again shortly.** means one refresh failed; the report tries again at the next refresh.

## Realtime and the Other Reports

| | Realtime | Other reports |
|---|---|---|
| Period | The last 30 minutes | The date range you choose |
| New events | Shown within seconds | Shown after the next build, every few minutes; see [Data as of](v2-Reports#data-as-of) |
| Traffic sources | The first source, as collected | Classified into channels, credited by the Property's attribution settings |
| Filters, comparison, other dimensions | None | Available on every table |

## Roles and Permissions

| To | Who |
|---|---|
| Open the Realtime report | Anyone who can view reports on the Property |
