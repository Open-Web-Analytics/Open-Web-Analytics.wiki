> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Campaign Tracking|Campaign-Tracking]].

Every session in 2.0 gets a **source**, a **medium**, a **campaign**, an **ad** and a **channel**. This page covers where those values come from, which of them OWA generates, and the three ways a session or user can be credited: by the session itself, by the visit that first acquired the user, and by the last non-direct visit within a lookback window.

## What is decided at ingest, and what at build

Two stages produce these values, and a rebuild can change only the second.

| Stage | What it writes | Changed by a cube rebuild? |
|---|---|---|
| **Ingest**, when the beacon arrives | The campaign tags read off the landing URL (`tagged_source`, `tagged_medium`, `tagged_campaign`, `tagged_search_terms`, `tagged_ad`), the referring host (`referer_host`) and the user's last non-direct visit (`prior_touch_*`), stored in `owa_event_raw` | **No.** Kept as collected |
| **Build**, when the scheduler builds the [[reporting cube\|v2-Reporting-Cubes]] | `source`, `medium`, `campaign`, `ad`, `channel` and their first-visit and attributed counterparts | **Yes.** A corrected site list, channel rule or lookback reaches history when you rebuild the affected days with `php cli.php cmd=cube-rebuild` |

A setting that changes how tags are read, such as **Read utm_ Campaign Parameters**, applies only to visits recorded after the change.

## Campaign parameters

OWA reads tags from the URL the session landed on. It reads its own parameters and, by default, the `utm_` ones. Each value is stored in `owa_event_raw` in the column shown:

<!-- BEGIN GENERATED: campaign-parameters -->

| Role | OWA parameter | `utm_` parameter | Stored in |
|---|---|---|---|
| `source` | `owa_source` | `utm_source` | `tagged_source` |
| `medium` | `owa_medium` | `utm_medium` | `tagged_medium` |
| `campaign` | `owa_campaign` | `utm_campaign` | `tagged_campaign` |
| `search_terms` | `owa_search_terms` | `utm_term` | `tagged_search_terms` |
| `ad` | `owa_ad` | `utm_content` | `tagged_ad` |

<!-- END GENERATED: campaign-parameters -->

- **`utm_` parameters** are read while **Read utm_ Campaign Parameters** (`campaignUtmParams`) is on. It is on by default. Set it for the installation under **Tracking Request Processing** on **Settings** > **Server configuration** > **General**, or for one Property on its **Details** screen.
- **When a URL carries both** conventions for the same role, the `owa_` value is used.
- **An empty parameter** (`owa_campaign=`) counts as absent.
- **Other parameter names.** The `campaignKeys` setting renames the parameter a role is read from, as role => parameter name, with the roles in the table above. A role it does not name keeps its `owa_` name. It is set on the Property's **Details** screen and on a Profile's **Campaign parameters** group. See [[Settings|v2-Settings]].
- **Ad type** (`owa_ad_type`) is not recorded. It is still removed from the page query.

### Click ids

When the landing URL carries **no** source, medium or campaign tag, OWA reads an ad network's click id instead:

<!-- BEGIN GENERATED: click-ids -->

| Parameter | Source | Medium |
|---|---|---|
| `gclid`, `gbraid`, `wbraid` | `google` | `cpc` |
| `msclkid` | `bing` | `cpc` |

<!-- END GENERATED: click-ids -->

A tagged link keeps its own tags, and the click id is ignored.

### Campaign parameters do not appear in page reports

OWA removes every campaign parameter the Property reads, `utm_` included, from the stored page query (`page_query`). It also removes its own control parameters and the parameters in the **URL Parameters** setting. A tagged visit to `/pricing?utm_source=newsletter` is reported as the page `/pricing`. The page location (`page_location`) keeps the full URL, and attribution reads the tags from it.

## Source, medium and campaign

OWA works these out from the session's first event, which carries the landing URL's tags and the referrer.

### Source

The tagged source if there is one, else the referring host, else **`(direct)`**. The parentheses mark a value OWA generated: a visit tagged `utm_source=direct` stays `direct`.

- Source is stored lowercased.
- A referring host loses a leading `www.`, so `www.example.com` and `example.com` are one source. Nothing else is removed: `m.facebook.com` stays apart from `facebook.com`.
- An Android app that opens a link sends `android-app://<package>` as its referrer, so the host is the package name. The apps below are recorded as their site's source instead.

<!-- BEGIN GENERATED: app-sources -->

| Android package | Source |
|---|---|
| `com.google.android.googlequicksearchbox` | `google.com` |

<!-- END GENERATED: app-sources -->

### Medium

The tagged medium, lowercased, if there is one. An untagged visit gets one of four generated values:

| The visit | Medium |
|---|---|
| Had no referrer | `(none)` |
| Came from a site on the AI assistant list | `ai-agent` |
| Came from a site on the search engine list | `organic` |
| Came from any other site, social networks and webmail included | `referral` |

A host is on the [site list](#site-lists) of its longest matching entry, so `gemini.google.com` is `ai-agent` and `mail.google.com` is `referral`, although both match the search list's `google`.

Whether a visit was social or paid is in its [channel](#channels). An untagged visit from a social network is medium `referral` and channel Organic Social.

### Campaign

| The visit | Campaign |
|---|---|
| Tagged with a campaign | The campaign, as collected |
| Tagged, but without a campaign | No value, shown as **(not set)** |
| Untagged | A placeholder named for how it arrived (below) |

The placeholders follow the untagged medium. A campaign row and its medium row count the same sessions:

<!-- BEGIN GENERATED: campaign-placeholders -->

| Untagged medium | Campaign |
|---|---|
| `(none)` | `(direct)` |
| `organic` | `(organic)` |
| `ai-agent` | `(ai-agent)` |
| any other | `(referral)` |

<!-- END GENERATED: campaign-placeholders -->

A tagged visit with no campaign is kept out of the placeholders. **(not set)** under the **Campaign** dimension shows links that are missing their campaign tag. The **Campaigns** report lists only tagged campaigns, without **(not set)** or the placeholders.

### Ad

The tagged ad (`owa_ad` or `utm_content`), as collected. An untagged visit has none.

### Search terms

The tagged search terms, as collected. Without them, the terms the search engine that referred the session put in its URL, read from the parameter the [search list](#site-lists) names for it. The engine is the referring host's longest matching entry, so `olive.example` is not `live` and a webmail host is no engine. Either way the terms are the session's first event's, on every row of the session. Most search engines no longer put the terms in the URL.

### (unknown)

A user whose acquiring visit was never captured has first-visit values OWA could not work out. Reports show these as **(unknown)**, which is distinct from **(not set)**. A filter selects them with **(unknown)** as the value, such as `firstSource==(unknown)`.

## Channels

A channel is the kind of traffic a session was: Direct, Organic Search, Paid Social, Email, AI Agent and so on. OWA reads it from the session's source, medium and campaign together. Source matters as well as medium: `google / cpc` is Paid Search and `facebook / cpc` is Paid Social.

### How the rules are evaluated

The rules are an **ordered list, and the first rule that matches wins**. A session that matches no rule is **Unassigned**.

- A rule names a channel and a set of conditions that must **all** match, or of which **any** must match. Conditions can nest.
- A condition tests `source`, `medium` or `campaign`. Values are compared **lowercased**.
- Operators: `equals`, `one_of`, `contains`, `starts_with`, `ends_with`, `regex`, and `in_list`, which tests against one of the [site lists](#site-lists) (`search`, `social`, `ai`, `video`, `shopping`, `webmail`).

In the shipped rules, AI Agent (9) is tested before the organic rules (10 to 14). An assistant's referral is AI Agent.

The shipped rules, in evaluation order:

<!-- BEGIN GENERATED: channels -->

| Order | Channel | When |
|---|---|---|
| 1 | Direct | source is `(direct)` **and** medium is one of `(not set)`, `(none)` |
| 2 | Cross-network | campaign contains `cross-network` |
| 3 | Paid Shopping | (source is on the `shopping` site list **or** campaign matches `^(.*(([^a-df-z]\|^)shop\|shopping).*)$`) **and** medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 4 | Paid Search | source is on the `search` site list **and** medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 5 | Paid Social | (source is on the `social` site list **or** source is `ig` **or** source starts with `ig_text_`) **and** medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 6 | Paid Video | source is on the `video` site list **and** medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 7 | Display | medium is one of `display`, `banner`, `expandable`, `interstitial`, `cpm` |
| 8 | Paid Other | medium matches `^(.*cp.*\|ppc\|retargeting\|paid.*)$` |
| 9 | AI Agent | medium is one of `ai-agent`, `ai-assistant` **or** source is on the `ai` site list |
| 10 | Organic Shopping | source is on the `shopping` site list **or** campaign matches `^(.*(([^a-df-z]\|^)shop\|shopping).*)$` |
| 11 | Organic Social | (source is on the `social` site list **or** source is `ig` **or** source starts with `ig_text_`) **or** medium is one of `social`, `social-network`, `social-media`, `sm`, `social network`, `social media` |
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

The shipped rules are in `conf/channels.php`. To change them, copy that file into the data directory's `conf/` (`owa-data/conf/` by default, see `OWA_DATA_DIR` on [[Configuration|v2-Configuration]]) under the same name, and edit the copy.

- The copy **replaces** the shipped one. It is not merged.
- OWA runs the copy only when nobody but the owner of OWA's files can write it, `conf/` or the data directory. Otherwise it uses the shipped rules, and **System health** names the copy and why. See [[File System Permissions|v2-File-System-Permissions#the-data-directory]].
- A rule's channel name must be 1 to 32 characters and may not be `Unassigned`. A rule OWA cannot read stops the build with an error that names the rule.
- New rules apply to days built after the change. To apply them to history, rebuild with `php cli.php cmd=cube-rebuild`. See [[Reporting Cubes|v2-Reporting-Cubes]].

## Site lists

Six lists of domains classify referrers and tagged sources:

| List | File | Used for |
|---|---|---|
| `search` | `conf/searchengines.php` | Medium `organic`; the Organic and Paid Search channels; search terms read from the referrer |
| `social` | `conf/socialnetworks.php` | The Organic and Paid Social channels |
| `ai` | `conf/aiassistants.php` | Medium `ai-agent`; the AI Agent channel |
| `video` | `conf/videosites.php` | The Organic and Paid Video channels |
| `shopping` | `conf/shoppingsites.php` | The Organic and Paid Shopping channels |
| `webmail` | `conf/webmailsites.php` | Nothing of its own. A webmail host is medium `referral` and channel Referral, and gives no search terms. Email is a channel only when the link is tagged as email |

The entries each list ships with:

<!-- BEGIN GENERATED: site-lists -->

| List | File | Entries |
|---|---|---|
| `search` | `conf/searchengines.php` | `google` (`q`), `yahoo` (`p`), `msn` (`q`), `bing` (`q`), `images.google` (`q`), `images.search.yahoo.com` (`p`), `aol` (`q`), `lycos` (`query`), `ask` (`q`), `altavista` (`q`), `netscape` (`query`), `cnn` (`query`), `about` (`terms`), `mamma` (`q`), `daum` (`q`), `eniro` (`search_word`), `naver` (`query`), `pchome` (`q`), `alltheweb` (`q`), `voila` (`rdata`), `virgilio` (`qs`), `live` (`q`), `baidu` (`wd`), `alice` (`qs`), `yandex` (`text`), `najdi` (`q`), `mama` (`query`), `seznam` (`q`), `search` (`q`), `wp` (`szukaj`), `onet` (`qt`), `szukacz` (`q`), `yam` (`k`), `kvasir` (`q`), `sesam` (`q`), `ozu` (`q`), `terra` (`query`), `mynet` (`q`), `ekolay` (`q`), `rambler` (`words`), `duckduckgo` (`q`), `search.brave.com` (`q`), `com.google.android.googlequicksearchbox` (`q`) |
| `social` | `conf/socialnetworks.php` | `facebook`, `twitter`, `pinterest`, `instagram`, `linkedin`, `t.co`, `x.com`, `reddit`, `tiktok`, `threads.net`, `threads.com`, `com.laurencedawson.reddit_sync`, `bsky.app`, `mastodon.social`, `tumblr`, `quora`, `snapchat`, `whatsapp`, `lnkd.in` |
| `ai` | `conf/aiassistants.php` | `chatgpt.com`, `chat.openai.com`, `gemini.google.com`, `claude.ai`, `copilot.microsoft.com`, `chat.deepseek.com`, `grok.com` |
| `video` | `conf/videosites.php` | `youtube`, `youtu.be`, `vimeo`, `dailymotion`, `twitch.tv`, `wistia`, `ted.com` |
| `shopping` | `conf/shoppingsites.php` | `amazon`, `ebay`, `etsy`, `walmart`, `aliexpress`, `shopping.google.com`, `target.com` |
| `webmail` | `conf/webmailsites.php` | `mail.google.com`, `inbox.google.com`, `outlook.live.com`, `mail.live.com`, `outlook.office.com`, `outlook.office365.com`, `mail.yahoo.com`, `mail.yahoo.co.jp`, `mail.aol.com`, `mail.yandex.ru`, `mail.yandex.com`, `mail.naver.com`, `mail.daum.net`, `email.seznam.cz`, `poczta.onet.pl`, `poczta.wp.pl`, `mail.rambler.ru` |

A search engine's search-term parameter is shown in brackets.

<!-- END GENERATED: site-lists -->

An entry matches **whole labels** of the host or tagged source. `google` matches `www.google.com` and a tagged `utm_source=google`. `t.co` matches `t.co` and its subdomain `x.t.co`, but not `microsoft.com`.

A host or tagged source is on **one list at most**: the list of its longest matching entry, across all six. `mail.google.com` is on `webmail` and `gemini.google.com` on `ai`, although both match the search list's `google`. A host that is itself an entry is always on that entry's list. The order of the lists and of their entries makes no difference.

To add entries, put a file of the same name in `owa-data/conf/`, under the same rule as the channel rules' copy. Unlike the channel rules, a site list file is **merged** with the shipped one: put only the new entries in it. A search engine entry also names the query parameter its search terms are in:

```php
<?php
// owa-data/conf/searchengines.php
return [
	['domain' => 'example-search.com', 'query_param' => 'q'],
];
```

Module developers can also change a list through its filter: `tracking.search_engine_registry`, `tracking.social_network_registry`, `tracking.ai_assistant_registry`, `tracking.video_site_registry`, `tracking.shopping_site_registry` and `tracking.webmail_site_registry`.

A changed list reaches past days when you rebuild them, as the channel rules do.

## Three ways to credit a visit

The cube carries each traffic-source value three times, once for each question:

| Question | Columns | Dimensions |
|---|---|---|
| How did **this session** arrive? | `source`, `medium`, `campaign`, `ad`, `channel`, `search_terms` | Source, Medium, Campaign, Ad, Channel, Search Terms, Source / Medium |
| How was **this user first acquired**? | `acq_source`, `acq_medium`, `acq_campaign`, `acq_ad`, `acq_channel`, `acq_search_terms` | First Source, First Medium, First Campaign, First Ad, First Channel, First Search Terms, First Source / Medium |
| Which visit gets **the credit** for this session? | `attributed_source`, `attributed_medium`, `attributed_campaign`, `attributed_ad`, `attributed_channel` | Attributed Source, Attributed Medium, Attributed Campaign, Attributed Ad, Attributed Channel, Attributed Source / Medium |

The tags as collected are also available, unclassified, as the Tagged Source, Tagged Medium and Tagged Campaign dimensions, on every row of the session. The referring host as observed is Referring Site.

### First visit

The first-visit values come from the landing of each user's first session, kept in the visitor store (`owa_visitor_acquisition`): the tags and referrer of the beacon that produced `first_visit`. First Search Terms are the tagged terms, else the terms a search engine put in the referring URL. A user whose landing never arrived shows **(unknown)**, First Search Terms included. They are classified by the same rules as the session's own values, so a user's First Source is the Source of their first session.

### Attributed: the last non-direct visit

A user who first arrives from a search and later comes back by typing the address has a session source of `(direct)`. The attributed values credit that return visit to the search instead:

| The session | Attributed values |
|---|---|
| Arrived with campaign tags or a referrer | The session's own values |
| Arrived directly, and the user's last tagged or referred visit is within the lookback | That earlier visit's values |
| Arrived directly, with no such visit within the lookback | The session's own: source `(direct)`, medium `(none)`, campaign `(direct)`, channel Direct |

At ingest, OWA stamps each session's first event with the user's most recent tagged or referred visit before it (`prior_touch_*`). The build applies the lookback window. After a lookback change, a rebuild changes past attribution in either direction.

### The attribution lookback

**Attribution lookback (days)** (`attribution_lookback_days`) sets how far back a direct session looks for the user's last non-direct visit.

- Default **90** days. Any whole number from **0** to **365**. At 0, every direct session is attributed to `(direct)`.
- Set it for the installation under **Reporting** on **Settings** > **Server configuration** > **General**, or for one Property on its **Details** screen. It is not a Profile setting.
- A change applies to days built after it. To apply it to history, rebuild those days with `cmd=cube-rebuild`.

## Reports

The reports under **Traffic** in the report navigation use these values as follows:

| Report | Grouped by | Credit |
|---|---|---|
| **Traffic** (the overview) | Channels and Campaigns share charts, Top Sources; Entry Pages and Referring Web Sites cards | Attributed, except Referring Web Sites, which is the session's |
| **Channels** | Attributed Channel | Attributed |
| **Search Terms** | Search Terms and Source, for sessions in the Organic Search channel | Session |
| **User Acquisition** | First Channel, and First Source / Medium, with new users, total users and sessions | First visit |
| **Search Engines** | Source, for sessions in the Organic Search channel | Session |
| **Referring Web Sites** | Source, for sessions with medium `referral` | Session |
| **Campaigns** | Attributed Campaign and Attributed Source / Medium, for tagged campaigns only | Attributed |
| **Ad Performance** | Attributed Ad, for sessions credited to an ad | Attributed |
| **Model Comparison** | Goal events, goal value, transactions and revenue by First Channel (**First Visit**) beside the same by Attributed Channel (**Last Touch in Window**) | Both |
| **Creative Performance** | Attributed Ad and Landing Page | Attributed |

![The Channels report](images/v2/channels-report.png)

![The Model Comparison report](images/v2/channels-model-comparison.png)

The **Dashboard**'s Channels card and the **Ecommerce** report's Revenue by Channel and Revenue by Source cards also use the attributed values. You can use any of the dimensions above in a custom report or through the [[REST API|v2-REST-API]].
