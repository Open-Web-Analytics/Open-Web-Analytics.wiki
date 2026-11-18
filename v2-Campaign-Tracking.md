> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Campaign Tracking|Campaign-Tracking]].

Campaign parameters on a link tell OWA where a visit came from: the newsletter, the ad network, the post. Add them to the links you place on other sites, in email and in ads. This page covers how to tag a link. How OWA classifies the tags into source, medium, campaign and channel, and which visit gets the credit, is on [[Channels and Attribution|v2-Channels-and-Attribution]].

## Tagging a link

Add the parameters to the query string of the link's URL:

```
https://www.example.com/pricing?owa_source=newsletter&owa_medium=email&owa_campaign=spring_sale&owa_ad=header_button
```

The same link with `utm_` parameters:

```
https://www.example.com/pricing?utm_source=newsletter&utm_medium=email&utm_campaign=spring_sale&utm_content=header_button
```

Nothing needs to be added to the page itself. The tracker sends the page's URL, and OWA reads the tags from it.

## Parameters

<!-- BEGIN GENERATED: campaign-parameters -->

| Role | OWA parameter | `utm_` parameter | Stored in |
|---|---|---|---|
| `source` | `owa_source` | `utm_source` | `tagged_source` |
| `medium` | `owa_medium` | `utm_medium` | `tagged_medium` |
| `campaign` | `owa_campaign` | `utm_campaign` | `tagged_campaign` |
| `search_terms` | `owa_search_terms` | `utm_term` | `tagged_search_terms` |
| `ad` | `owa_ad` | `utm_content` | `tagged_ad` |

<!-- END GENERATED: campaign-parameters -->

The **Stored in** column is the column of `owa_event_raw` the value is kept in, as it was on the URL.

| Role | Use it for | Example values |
|---|---|---|
| `source` | Who sent the visit: the site, the mailing list, the ad network | `newsletter`, `facebook`, `partner_site` |
| `medium` | The kind of traffic. The channel rules read it, so use the values they test for, such as `email`, `cpc`, `display`, `social`, `affiliate` | `email`, `cpc` |
| `campaign` | The promotion or theme the link belongs to | `spring_sale`, `monthly_newsletter` |
| `search_terms` | The paid keyword that showed the ad | `blue mugs` |
| `ad` | Which ad, banner or link within the campaign was clicked | `header_button`, `red_banner` |

The medium values each channel matches are in the channel rules on [[Channels and Attribution|v2-Channels-and-Attribution#channels]]. A medium the rules do not know leaves the visit's channel **Unassigned**.

## How the parameters are read

- **The prefix.** `owa_` is the install's `ns` setting. An install with another `ns` reads its own prefix.
- **`utm_` parameters** are read while **Read utm_ Campaign Parameters** (`campaignUtmParams`) is on, the default. It is set for the install on **Settings** > **Server configuration** > **General**, or for one Property on its **Details** screen.
- **Both conventions on one URL.** The `owa_` value is used.
- **An empty parameter**, such as `owa_campaign=`, counts as absent.
- **Other parameter names.** **Campaign Parameter Names** (`campaignKeys`) renames the parameter a role is read from, as role=parameter pairs, such as `source=src, medium=channel`. A role it does not name keeps its `owa_` name. It is on the Property's **Details** screen and, for one Profile, under **Campaign parameters** on the Profile's **Observation settings** tab.
- **A changed setting** applies to visits recorded after the change.

## Only the landing page's tags count

OWA reads the tags from the URL of the event that starts a session, and from no other event. A session ends after the tracker's `sessionLength` of inactivity, 1800 seconds by default.

A visitor who follows a tagged link while a session is still going keeps that session, and the link's tags are not recorded. Test a tagged link in a new private window, or after 30 minutes away from the site.

## Click ids

When the landing URL carries no source, medium or campaign tag, OWA reads an ad network's click id instead:

<!-- BEGIN GENERATED: click-ids -->

| Parameter | Source | Medium |
|---|---|---|
| `gclid`, `gbraid`, `wbraid` | `google` | `cpc` |
| `msclkid` | `bing` | `cpc` |

<!-- END GENERATED: click-ids -->

A link that carries tags keeps them, and its click id is ignored.

## Untagged visits

A visit with no tags gets a campaign named after how it arrived:

<!-- BEGIN GENERATED: campaign-placeholders -->

| Untagged medium | Campaign |
|---|---|
| `(none)` | `(direct)` |
| `organic` | `(organic)` |
| `ai-agent` | `(ai-agent)` |
| any other | `(referral)` |

<!-- END GENERATED: campaign-placeholders -->

A tagged visit with no campaign tag shows as **(not set)** under the **Campaign** dimension. Use it to find links that are missing their campaign.

## Tags and the page reports

OWA removes every campaign parameter it reads, `utm_` included, from the stored page query (`page_query`), along with its own control parameters and those in the **URL Parameters** setting (`query_string_filters`). A visit to `/pricing?utm_source=newsletter` is reported as the page `/pricing`. The page location (`page_location`) keeps the full URL.

## Seeing the tags in reports

| To see | Use |
|---|---|
| The tags as they were on the links | The **Tagged Source**, **Tagged Medium** and **Tagged Campaign** dimensions |
| Tagged campaigns and the sessions they are credited with | The **Campaigns** report |
| Which ad or link was clicked | The **Ad Performance** and **Creative Performance** reports |
| Every session's source, tagged or not | The **Channels** report and the **Source** and **Medium** dimensions |

See [[Reports|v2-Reports]] and [[Metrics and Dimensions|v2-Metrics-and-Dimensions]].

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| `owa_ad_type` | Not recorded. 2.0 has no ad type. The parameter is still removed from the stored page query, so links carrying it are reported as one page |
| `trafficAttributionMode` (direct or original) and the `campaignAttributionWindow` tracker option | Removed. Reports carry the session's own source, the user's first source, and the last non-direct source within **Attribution lookback (days)**. See [[Channels and Attribution\|v2-Channels-and-Attribution#three-ways-to-credit-a-visit]] |
| The `owa_c` campaign cookie and the `latestAttributions` dimension | Removed. The tracker keeps no campaign cookie. OWA stores each visitor's last non-direct visit on the server and stamps it on the next session as `prior_touch_*` |
| Medium values `organic-search`, `direct`, `feeds` generated for untagged visits | `organic`, `(none)`, `ai-agent` and `referral`. See [[Channels and Attribution\|v2-Channels-and-Attribution#medium]] |
