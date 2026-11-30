> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Campaign Tracking|Campaign-Tracking]].

Campaign parameters on a link tell OWA where a visit came from. Add them to the links you place on other sites, in email and in ads. How OWA turns them into source, medium, campaign and channel is on [[Channels and Attribution|v2-Channels-and-Attribution]].

## Tagging a Link

Add the parameters to the query string of the link's URL:

```
https://www.example.com/pricing?owa_source=newsletter&owa_medium=email&owa_campaign=spring-sale&owa_ad=header_button
```

The same link with `utm_` parameters:

```
https://www.example.com/pricing?utm_source=newsletter&utm_medium=email&utm_campaign=spring-sale&utm_content=header_button
```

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

| Role | Use it for | Example values |
|---|---|---|
| `source` | Who sent the visit: the site, the mailing list, the ad network | `newsletter`, `facebook`, `partner_site` |
| `medium` | The kind of traffic. Use a value the [[channel rules\|v2-Channels-and-Attribution#channels]] test for, such as `email`, `cpc`, `display`, `social` or `affiliate`. A medium the rules do not know puts the visit in the **Unassigned** channel | `email`, `cpc` |
| `campaign` | The promotion the link belongs to | `spring-sale`, `monthly_newsletter` |
| `search_terms` | The paid keyword that showed the ad | `blue mugs` |
| `ad` | Which ad, banner or link in the campaign was clicked | `header_button`, `red_banner` |

- When a URL carries both an `owa_` and a `utm_` parameter for the same role, the `owa_` value is used.
- An empty parameter, such as `owa_campaign=`, counts as absent.
- The parameters are removed from the page's address in page reports: a visit to `/pricing?utm_source=newsletter` is counted as the page `/pricing`.

### Click IDs

When the landing URL carries no source, medium or campaign parameter, OWA reads an ad network's click id instead:

<!-- BEGIN GENERATED: click-ids -->

| Parameter | Source | Medium |
|---|---|---|
| `gclid`, `gbraid`, `wbraid` | `google` | `cpc` |
| `msclkid` | `bing` | `cpc` |

<!-- END GENERATED: click-ids -->

A link that carries campaign parameters keeps them, and its click id is ignored.

## Settings

On **Settings → Property → Details**:

| Setting | What it does |
|---|---|
| **Read utm_ Campaign Parameters** | Reads the `utm_` parameters as well as the `owa_` ones. On by default. The installation's value is under **Tracking Request Processing** on **Settings → Server configuration → General** |
| **Campaign Parameter Names** | Renames the parameter a role is read from, as role=parameter pairs separated by commas, such as `source=src, medium=channel`. A role not named keeps its `owa_` name. One Profile can have its own, under **Campaign parameters** on its **Observation settings** tab |

A changed setting applies to visits recorded after the change.

## Only the Landing Page's Parameters Count

OWA reads the parameters from the page that starts a session. A visitor who follows a tagged link while a session is still going keeps that session, and the link's parameters are not recorded. A session ends after 30 minutes without activity.

To test a tagged link, open it in a new private window.

## Seeing Campaigns in Reports

![The Campaigns report: sessions of the spring-sale newsletter campaign over time](images/v2/campaign-tracking/campaigns-report.png)

| To see | Use |
|---|---|
| Tagged campaigns, with the source and medium of each | **Traffic → Campaigns**. Untagged visits are left out |
| Which ad or link was clicked | **Traffic → Ad Performance**, and **Traffic → Creative Performance** for the landing page each ad led to |
| The parameters exactly as they were on the links | The **Tagged Source**, **Tagged Medium** and **Tagged Campaign** dimensions, in a [[custom report\|v2-Custom-Reports]] |
| Links tagged without a campaign | **(not set)** under the **Campaign** dimension |

The campaign an untagged visit gets, such as **(direct)** or **(organic)**, is listed on [[Channels and Attribution|v2-Channels-and-Attribution#campaign]].

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| `owa_ad_type` | Not recorded. It is still removed from the page's address |
| `trafficAttributionMode` and the `campaignAttributionWindow` tracker option | Removed. See [[Channels and Attribution\|v2-Channels-and-Attribution#three-ways-to-credit-a-visit]] |
| The `owa_c` campaign cookie | Removed. The tracker keeps no campaign cookie |
| Untagged medium `direct` | `(none)`. See [[Channels and Attribution\|v2-Channels-and-Attribution#medium]] |
| Untagged medium `organic-search` | `organic` |
| Untagged medium `social-network` | `referral`, in the Organic Social channel |
| Untagged medium `referral` | `referral`, or `ai-agent` for a site on the AI assistant list |
