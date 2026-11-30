> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Campaign Tracking|Campaign-Tracking]].

Every session has a **source**, a **medium**, a **campaign**, an **ad** and a **channel**. They come from the [[campaign parameters|v2-Campaign-Tracking]] on the page the session landed on, or, without them, from the site that referred it.

## Source, Medium and Campaign

### Source

| The visit | Source |
|---|---|
| Tagged with a source | The tagged source, in lower case |
| Referred by another site | The referring host, in lower case and without a leading `www.`. `m.facebook.com` and `facebook.com` are two sources |
| Opened from an Android app | The app's package name, except for the apps below, which are recorded as their site |
| Neither | **(direct)** |

A value in parentheses is one OWA generated. A link tagged `utm_source=direct` has the source `direct`.

<!-- BEGIN GENERATED: app-sources -->

| Android package | Source |
|---|---|
| `com.google.android.googlequicksearchbox` | `google.com` |

<!-- END GENERATED: app-sources -->

### Medium

The tagged medium, in lower case. An untagged visit gets one of these:

| The visit | Medium |
|---|---|
| Had no referrer | `(none)` |
| Came from a site on the AI assistant list | `ai-agent` |
| Came from a site on the search engine list | `organic` |
| Came from any other site, social networks and webmail included | `referral` |

Whether a visit was social or paid is in its [channel](#channels). An untagged visit from a social network has the medium `referral` and the channel Organic Social.

### Campaign

| The visit | Campaign |
|---|---|
| Tagged with a campaign | The tagged campaign |
| Tagged, but without a campaign | **(not set)** |
| Untagged | A name for how it arrived, below |

<!-- BEGIN GENERATED: campaign-placeholders -->

| Untagged medium | Campaign |
|---|---|
| `(none)` | `(direct)` |
| `organic` | `(organic)` |
| `ai-agent` | `(ai-agent)` |
| any other | `(referral)` |

<!-- END GENERATED: campaign-placeholders -->

The **Campaigns** report lists only tagged campaigns: it leaves out **(not set)** and these names.

### Ad and Search Terms

| Value | Where it comes from |
|---|---|
| Ad | The tagged ad (`owa_ad` or `utm_content`). An untagged visit has none |
| Search terms | The tagged search terms. Without them, the terms in the referring search engine's URL, read from the parameter its [site list](#site-lists) entry names. Most search engines no longer put the terms in the URL |

### (unknown)

A user whose first visit was never recorded has **(unknown)** for the first-visit values below. **(unknown)** is not the same as **(not set)**. To filter on it, use **(unknown)** as the value.

## Channels

A channel is the kind of traffic a session was, such as Direct, Organic Search, Paid Social, Email or AI Agent. It is read from the session's source, medium and campaign together: `google / cpc` is Paid Search and `facebook / cpc` is Paid Social.

The rules are tested in order, and the first rule that matches gives the channel. A session that matches no rule is **Unassigned**. Values are compared in lower case. "On the `search` site list" and the like refer to the [site lists](#site-lists).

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

## Site Lists

Six lists of domains classify referrers and tagged sources:

| List | Used for |
|---|---|
| `search` | The medium `organic`, the Organic Search and Paid Search channels, and search terms read from the referrer |
| `social` | The Organic Social and Paid Social channels |
| `ai` | The medium `ai-agent` and the AI Agent channel |
| `video` | The Organic Video and Paid Video channels |
| `shopping` | The Organic Shopping and Paid Shopping channels |
| `webmail` | Nothing of its own: a webmail host is the medium `referral` and the channel Referral. Email is a channel only when the link is tagged as email |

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

An entry matches **whole labels** of the host or tagged source. `google` matches `www.google.com` and a tagged `utm_source=google`. `t.co` matches `t.co` and `x.t.co`, but not `microsoft.com`.

A host is on **one list at most**: the list of its longest matching entry. `mail.google.com` is on `webmail` and `gemini.google.com` on `ai`, although both match the `search` list's `google`.

## Changing the Rules and Lists

The channel rules and site lists are files in OWA's `conf/` directory, changed by whoever runs the server. To change one, put a file of the same name in the [[data directory's|v2-Configuration]] `conf/` (`owa-data/conf/` unless `OWA_DATA_DIR` names another).

| File | Your copy |
|---|---|
| `conf/channels.php`, the channel rules | **Replaces** the shipped file. Copy the whole file and edit the copy |
| `conf/searchengines.php`, `socialnetworks.php`, `aiassistants.php`, `videosites.php`, `shoppingsites.php`, `webmailsites.php` | Is **added to** the shipped list. Put only the new entries in it |

A rule names a channel and conditions that must **all** match, or of which **any** must match. A condition is a field (`source`, `medium` or `campaign`), an operator (`equals`, `one_of`, `contains`, `starts_with`, `ends_with`, `regex` or `in_list`, which names a site list) and a value. Conditions can be nested:

```php
[ 'channel' => 'Partners', 'all' => [
    [ 'source', 'one_of', [ 'partner-a', 'partner-b' ] ],
    [ 'medium', 'equals', 'referral' ],
] ],
```

A channel name is 1 to 32 characters and cannot be `Unassigned`. A rule OWA cannot read stops the reporting build, with an error that names the rule.

A search engine entry also names the URL parameter its search terms are in:

```php
<?php
// owa-data/conf/searchengines.php
return [
	['domain' => 'example-search.com', 'query_param' => 'q'],
];
```

OWA runs a copy only when [[nobody but the owner of OWA's files can write it|v2-File-System-Permissions#the-data-directory]]. Otherwise it uses the shipped file, and **System health** names the copy and the reason.

A change to these files, or to [Attribution lookback (days)](#attribution-lookback), applies to days built after it. To apply it to past days, [[rebuild them|v2-Command-Line-Interface#cube-rebuild]] with `php cli.php cmd=cube-rebuild`.

## Three Ways to Credit a Visit

Each value is available three times, one for each question:

| Question | Dimensions |
|---|---|
| How did **this session** arrive? | Source, Medium, Campaign, Ad, Channel, Search Terms, Source / Medium |
| How was **this user first acquired**? | First Source, First Medium, First Campaign, First Ad, First Channel, First Search Terms, First Source / Medium |
| Which visit gets **the credit** for this session? | Attributed Source, Attributed Medium, Attributed Campaign, Attributed Ad, Attributed Channel, Attributed Source / Medium |

The first-visit values are those of the user's first session, classified by the same rules.

The attributed values credit a direct return visit to the visit that brought the user before. A user who first arrives from a search and later comes back by typing the address has the session source **(direct)** and the attributed source of the search:

| The session | Attributed values |
|---|---|
| Arrived with campaign parameters or a referrer | The session's own |
| Arrived directly, and the user's last tagged or referred visit is within the lookback | That earlier visit's |
| Arrived directly, with no such visit within the lookback | The session's own: source **(direct)**, medium `(none)`, campaign **(direct)**, channel Direct |

The **Tagged Source**, **Tagged Medium** and **Tagged Campaign** dimensions hold the campaign parameters as they were on the link. **Referring Site** is the referring host.

### Attribution Lookback

**Attribution lookback (days)** sets how far back a direct session looks for the user's last tagged or referred visit. It is on **Settings → Property → Details**, and for the installation under **Reporting** on **Settings → Server configuration → General**.

| Value | Means |
|---|---|
| 90 | The default |
| 0 to 365 | The range. At 0, every direct session is attributed to **(direct)** |

## Reports

The reports under **Traffic**:

| Report | What it shows | Credit |
|---|---|---|
| **Overview** | Channels and Campaigns charts, Top Sources, Entry Pages and Referring Web Sites | Attributed, except Referring Web Sites, which is the session's |
| **Channels** | Sessions by Attributed Channel | Attributed |
| **Search Terms** | Search Terms and Source, for sessions in the Organic Search channel | Session |
| **User Acquisition** | New users, total users and sessions by First Channel and First Source / Medium | First visit |
| **Search Engines** | Sessions by Source, in the Organic Search channel | Session |
| **Referring Web Sites** | Sessions by Source, with the medium `referral` | Session |
| **Campaigns** | Tagged campaigns, by Attributed Campaign and Attributed Source / Medium | Attributed |
| **Ad Performance** | Sessions by Attributed Ad | Attributed |
| **Model Comparison** | Goal events, goal value, transactions and revenue by First Channel (**First Visit**) beside the same by Attributed Channel (**Last Touch in Window**) | Both |
| **Creative Performance** | Sessions by Attributed Ad and Landing Page | Attributed |

![The Channels report: sessions by attributed channel over time](images/v2/reports/detail-report.png)

![The Model Comparison report: goal events, goal value, transactions and revenue by first channel, above the same by attributed channel](images/v2/channels-and-attribution/model-comparison.png)

The **Dashboard**'s Channels card and the **Ecommerce** report's Revenue by Channel and Revenue by Source also use the attributed values. Every dimension above can be used in a [[custom report|v2-Custom-Reports]].

## Things to Keep in Mind

### Why Channel Totals Differ

The same sessions give different totals by each of the [three ways to credit a visit](#three-ways-to-credit-a-visit). A user who arrives from a Google search, then comes back twice within the [lookback](#attribution-lookback) by typing the address, has three sessions:

| Grouped by | Organic Search | Direct |
|---|---|---|
| **Channel**, the session's own | 1 | 2 |
| **Attributed Channel**, as on **Channels** | 3 | 0 |
| **First Channel**, as on **User Acquisition** | 3 | 0 |

### Model Comparison

The two tables of **Model Comparison** count the same goal events, transactions and revenue, credited to different channels. **First Visit** counts those of a user whose first visit was never recorded under [(unknown)](#unknown).

### Another Device or Cleared Cookies

The first-visit and attributed values belong to the browser's [[visitor cookie|v2-Privacy#cookies]]. A person who comes back on another device, after clearing cookies, or after the cookie's [[lifetime|v2-Tracking-Tag#cookie-lifetimes]] has run out is a new user: their first channel is that session's channel, and a direct arrival counts as Direct.

### Unassigned

A session is **Unassigned** when no rule matches its source, medium and campaign, such as a tagged medium the rules do not know: `utm_source=mailchimp&utm_medium=newsletter` is Unassigned. Tag email links with `utm_medium=email` to count them as Email, or [add a rule](#changing-the-rules-and-lists) for your own mediums.

### A Date Range Across a Change

Days keep the channels they were built with. In a date range that spans a change to the rules, the site lists or **Attribution lookback (days)**, the days built before the change are classified the old way until they are [rebuilt](#changing-the-rules-and-lists).

## Roles and Permissions

| To | Who |
|---|---|
| Read the reports | Anyone who can view reports on the Property |
| Change **Attribution lookback (days)** on a Property | Administrators |
| Change the channel rules and site lists | Whoever can write to the server's data directory |

## Changes from 1.x

- Channels are new.
- The first-visit and attributed values, with **Attribution lookback (days)**, replace 1.x's `trafficAttributionMode` and its [[campaign cookie|v2-Campaign-Tracking#changes-from-1x]].
- [[Sessions migrated from 1.x|Upgrading-from-1.x]] are classified by these rules from their referrer and campaign parameters.
