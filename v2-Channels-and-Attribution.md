> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Campaign Tracking|Campaign-Tracking]].

Every session in 2.0 gets a **source**, a **medium**, a **campaign** and a **channel**. This page covers where those values come from, which of them OWA generates, and the three ways a session or user can be credited: by the session itself, by the visit that first acquired the user, and by the last non-direct visit within a lookback window.

## What is decided at ingest, and what at build

Two stages produce these values, and they differ in what a rebuild can change.

| Stage | What it writes | Changed by a cube rebuild? |
|---|---|---|
| **Ingest**, when the beacon arrives | The campaign tags read off the landing URL (`tagged_source`, `tagged_medium`, `tagged_campaign`, `tagged_terms`, `tagged_ad`, `tagged_ad_type`) and the referring host, stored in `owa_event_raw` | **No.** They are what the visit claimed, kept as collected |
| **Build**, when the scheduler builds the [[reporting cube\|v2-Reporting-Cubes]] | `source`, `medium`, `campaign`, `channel` and their first-visit and attributed counterparts | **Yes.** A corrected site list, channel rule or lookback reaches history when the affected days are rebuilt with `php cli.php cmd=cube-rebuild` |

A setting that changes how tags are read, such as `campaignUtmParams` below, therefore applies only to visits recorded after the change.

## Campaign parameters

Tags are read from the URL the session landed on. OWA reads its own parameters and, by default, the `utm_` ones:

| Role | OWA parameter | `utm_` parameter |
|---|---|---|
| Source | `owa_source` | `utm_source` |
| Medium | `owa_medium` | `utm_medium` |
| Campaign | `owa_campaign` | `utm_campaign` |
| Search terms | `owa_search_terms` | `utm_term` |
| Ad | `owa_ad` | `utm_content` |
| Ad type | `owa_ad_type` | none |

- The `owa_` prefix is the install's `ns` setting, so an install with a different namespace reads its own prefix.
- **`utm_` parameters** are read while the **Read utm_ Campaign Parameters** setting (`campaignUtmParams`) is on. It is on by default, set install-wide and overridable per Property.
- **When a URL carries both** conventions for the same role, the `owa_` value is used.
- An empty parameter (`owa_campaign=`) counts as absent.

### Click ids

When the landing URL carries **no** source, medium or campaign tag, OWA reads an ad network's click id instead:

| Parameter | Source | Medium |
|---|---|---|
| `gclid`, `gbraid`, `wbraid` | `google` | `cpc` |
| `msclkid` | `bing` | `cpc` |

A tagged link keeps its own tags; the click id is ignored.

### Campaign parameters do not appear in page reports

Every campaign parameter the Property reads, `utm_` included, is removed from the stored page query (`page_query`), along with OWA's own control parameters and the Profile's **URL Parameters** filter. A tagged visit to `/pricing?utm_source=newsletter` is reported as the page `/pricing`. The full URL is kept in the page location, which is what attribution reads.

## Source, medium and campaign

These are worked out from the session's first event, which carries the landing URL's tags and the referrer.

### Source

The tagged source if there is one, else the referring host, else **`(direct)`**. Source is stored lowercased.

The parentheses mark a value OWA generated. A visit tagged `utm_source=direct` stays `direct`.

### Medium

The tagged medium if there is one. An untagged visit gets one of four generated values:

| The visit | Medium |
|---|---|
| Had no referrer | `(none)` |
| Came from a site on the AI assistant list | `ai-agent` |
| Came from a site on the search engine list | `organic` |
| Came from any other site, social networks included | `referral` |

The AI assistant list is tested first, so an assistant hosted on a search engine's domain is `ai-agent`, not `organic`.

Medium does not say whether a visit was social or paid. That distinction belongs to the [channel](#channels): an untagged visit from a social network is medium `referral` and channel Organic Social.

### Campaign

| The visit | Campaign |
|---|---|
| Tagged with a campaign | The campaign, as collected |
| Tagged, but without a campaign | No value, shown as **(not set)** |
| Untagged | A placeholder named for how it arrived: `(direct)`, `(organic)`, `(ai-agent)` or `(referral)` |

The placeholders follow the untagged medium (`(none)` gives `(direct)`), so a campaign row and its medium row count the same sessions. A tagged visit with no campaign is kept out of the placeholders. **(not set)** in a campaign report is a sign of links missing their campaign tag.

### (unknown)

A user whose acquiring visit was never captured has first-visit values OWA could not work out. Reports show these as **(unknown)**, which is distinct from (not set).

## Channels

A channel is the kind of traffic a session was: Direct, Organic Search, Paid Social, Email, AI Agent and so on. It is read from the session's source, medium and campaign together. Source matters as well as medium: `google / cpc` is Paid Search and `facebook / cpc` is Paid Social.

### How the rules are evaluated

The rules are an **ordered list, and the first rule that matches wins**. A session that matches no rule is **Unassigned**.

- A rule names a channel and a set of conditions that must **all** match, or of which **any** must match. Conditions can nest.
- A condition tests `source`, `medium` or `campaign`. Values are compared **lowercased**.
- Operators: `equals`, `one_of`, `contains`, `starts_with`, `ends_with`, `regex`, and `in_list`, which tests against one of the [site lists](#site-lists) (`search`, `social`, `ai`, `video`, `shopping`).

Order is significant. In the shipped rules, AI Agent comes before the organic rules, so an assistant's referral is never counted as Referral or Organic Search.

The shipped rules, in evaluation order:

<!-- BEGIN GENERATED: channels -->

| Order | Channel | When |
|---|---|---|
| 1 | Direct | source is `(direct)` **and** medium is one of `(not set)`, `(none)` |
| 2 | Cross-network | campaign contains `cross-network` |
| 3 | Paid Shopping | (source is on the `shopping` site list **or** campaign matches `^(.*(([^a-df-z]\|^)shop\|shopping).*)$`) **and** medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 4 | Paid Search | source is on the `search` site list **and** medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 5 | Paid Social | source is on the `social` site list **and** medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 6 | Paid Video | source is on the `video` site list **and** medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 7 | Display | medium is one of `display`, `banner`, `expandable`, `interstitial`, `cpm` |
| 8 | Paid Other | medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 9 | AI Agent | medium is one of `ai-agent`, `ai-assistant` **or** source is on the `ai` site list |
| 10 | Organic Shopping | source is on the `shopping` site list **or** campaign matches `^(.*(([^a-df-z]\|^)shop\|shopping).*)$` |
| 11 | Organic Social | source is on the `social` site list **or** medium is one of `social`, `social-network`, `social-media`, `sm`, `social network`, `social media` |
| 12 | Organic Video | source is on the `video` site list **or** medium contains `video` |
| 13 | Organic Search | source is on the `search` site list **or** medium is `organic` |
| 14 | Referral | medium is one of `referral`, `app`, `link` |
| 15 | Email | source is one of `email`, `e-mail`, `e_mail`, `e mail` **or** medium is one of `email`, `e-mail`, `e_mail`, `e mail` |
| 16 | Affiliates | medium is `affiliate` |
| 17 | Audio | medium is `audio` |
| 18 | SMS | source is `sms` **or** medium is `sms` |
| 19 | Mobile Push Notifications | medium ends with `push` **or** medium contains `mobile` **or** medium contains `notification` **or** source is `firebase` |
| — | Unassigned | No rule matched |

<!-- END GENERATED: channels -->

### Changing the rules

The shipped rules are in `conf/channels.php`. To change them, copy that file to the data directory (`owa-data/` by default, see `OWA_DATA_DIR` on [[Configuration]]) under the same name and edit the copy.

- The data-directory file **replaces** the shipped one. It is not merged, because a merge could only append rules after the existing ones.
- A rule's channel name must be 1 to 32 characters and may not be `Unassigned`. A file OWA cannot read stops the build with an error naming the rule.
- New rules apply to days built after the change. To apply them to history, rebuild: `php cli.php cmd=cube-rebuild`. See [[Reporting Cubes|v2-Reporting-Cubes]].

## Site lists

Five lists of domains classify referrers and tagged sources:

| List | File | Used for |
|---|---|---|
| `search` | `conf/searchengines.php` | Medium `organic`; Organic and Paid Search channels |
| `social` | `conf/socialnetworks.php` | Organic and Paid Social channels |
| `ai` | `conf/aiassistants.php` | Medium `ai-agent`; AI Agent channel |
| `video` | `conf/videosites.php` | Organic and Paid Video channels |
| `shopping` | `conf/shoppingsites.php` | Organic and Paid Shopping channels |

The entries each list ships with:

<!-- BEGIN GENERATED: site-lists -->

| List | File | Entries |
|---|---|---|
| `search` | `conf/searchengines.php` | `google` (`q`), `yahoo` (`p`), `msn` (`q`), `bing` (`q`), `images.google` (`q`), `images.search.yahoo.com` (`p`), `aol` (`q`), `lycos` (`query`), `ask` (`q`), `altavista` (`q`), `netscape` (`query`), `cnn` (`query`), `about` (`terms`), `mamma` (`q`), `daum` (`q`), `eniro` (`search_word`), `naver` (`query`), `pchome` (`q`), `alltheweb` (`q`), `voila` (`rdata`), `virgilio` (`qs`), `live` (`q`), `baidu` (`wd`), `alice` (`qs`), `yandex` (`text`), `najdi` (`q`), `mama` (`query`), `seznam` (`q`), `search` (`q`), `wp` (`szukaj`), `onet` (`qt`), `szukacz` (`q`), `yam` (`k`), `kvasir` (`q`), `sesam` (`q`), `ozu` (`q`), `terra` (`query`), `mynet` (`q`), `ekolay` (`q`), `rambler` (`words`), `duckduckgo` (`q`), `search.brave.com` (`q`), `com.google.android.googlequicksearchbox` (`q`) |
| `social` | `conf/socialnetworks.php` | `facebook`, `twitter`, `pinterest`, `instagram`, `linkedin`, `t.co`, `x.com`, `reddit`, `tiktok`, `threads.net`, `bsky.app`, `mastodon.social`, `tumblr`, `quora`, `snapchat`, `whatsapp`, `lnkd.in` |
| `ai` | `conf/aiassistants.php` | `chatgpt.com`, `chat.openai.com`, `gemini.google.com`, `claude.ai`, `copilot.microsoft.com`, `chat.deepseek.com`, `grok.com` |
| `video` | `conf/videosites.php` | `youtube`, `youtu.be`, `vimeo`, `dailymotion`, `twitch.tv`, `wistia`, `ted.com` |
| `shopping` | `conf/shoppingsites.php` | `amazon`, `ebay`, `etsy`, `walmart`, `aliexpress`, `shopping.google.com`, `target.com` |

A search engine's search-term parameter is shown in brackets.

<!-- END GENERATED: site-lists -->

An entry matches **whole labels** of the host or tagged source. `google` matches `www.google.com` and a tagged `utm_source=google`; `t.co` matches `t.co` and `x.t.co` but not `microsoft.com`. A subdomain of an entry matches; a longer name containing it does not.

To add entries, put a file of the same name in the data directory. Unlike the channel rules, a site list file is **merged** with the shipped one, so it only needs the new entries:

```php
<?php
return [
	['domain' => 'example-search.com'],
];
```

Module developers can also change a list through its filter: `tracking.search_engine_registry`, `tracking.social_network_registry`, `tracking.ai_assistant_registry`, `tracking.video_site_registry` and `tracking.shopping_site_registry`.

As with the channel rules, a changed list reaches past days when they are rebuilt.

## Three ways to credit a visit

The cube carries each of source, medium, campaign, ad and channel three times, once for each question:

| Question | Columns | Dimensions |
|---|---|---|
| How did **this session** arrive? | `source`, `medium`, `campaign`, `channel` | Source, Medium, Campaign, Channel |
| How was **this user first acquired**? | `acq_source`, `acq_medium`, `acq_campaign`, `acq_channel` | First Source, First Medium, First Campaign, First Channel |
| Which visit gets **the credit** for this session? | `attributed_source`, `attributed_medium`, `attributed_campaign`, `attributed_channel` | Attributed Source, Attributed Medium, Attributed Campaign, Attributed Channel |

The tags as collected are also available, unclassified, as Tagged Source, Tagged Medium and Tagged Campaign.

### First visit

The first-visit values come from the visitor store, which records the session that acquired each user. They are read by the same rules as the session's own values, so a user's First Source is exactly what the Source of their first session was.

### Attributed: the last non-direct visit

A user who first arrives from a search and later comes back by typing the address has a session source of `(direct)`. The attributed values credit that return visit to the search instead:

| The session | Attributed values |
|---|---|
| Arrived with campaign tags or a referrer | The session's own values |
| Arrived directly, and the user's last tagged or referred visit is within the lookback | That earlier visit's values |
| Arrived directly, with no such visit within the lookback | `(direct)` |

At ingest, every session that arrives with tags or a referrer is recorded as the user's last non-direct visit, and a session that arrives directly is stamped with that visit. The build applies the lookback window, so changing the lookback and rebuilding changes past attribution in either direction.

### The attribution lookback

**Attribution lookback (days)** (`attribution_lookback_days`) sets how far back a direct session looks for the user's last non-direct visit.

- Default **90** days; any whole number from **0** to **365**. At 0, every direct session is attributed to `(direct)`.
- Set install-wide under **Reporting**, and overridable per Property. It is not a Profile setting: one cube per Property applies it.
- A change applies to days built after it. To apply it to history, rebuild those days with `cmd=cube-rebuild`.

## Reports

All three are under **Traffic** in the report navigation.

| Report | What it groups by |
|---|---|
| **Channels** | Attributed Channel |
| **User Acquisition** | First Channel, and First Source / Medium, with new users, total users and sessions |
| **Model Comparison** | Goal conversions, transactions and revenue by First Channel (**First Visit**) beside the same by Attributed Channel (**Last Touch in Window**) |

The dashboard's channel widget and the e-commerce report's source breakdown also use the attributed values. Any of the dimensions above can be used in a custom report or through the [[REST API]].
