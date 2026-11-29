> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Organizations, Properties and Profiles|Organizations-Properties-and-Profiles]].

OWA organizes what it tracks in three tiers.

| Tier | What it is | What belongs to it |
|---|---|---|
| **Organization** | The top of the hierarchy. An install has one. | Every Property and every user account |
| **Property** | A website. Reports are of a Property. | Its Profiles, its reporting cube, goal event definitions, custom dimensions, a reporting retention window, and who has access |
| **Observation Profile** | One way the Property is tracked, with its own tracking id (`siteId`) and tracking bundle | Its tag settings, observation settings and the events collected under its id |

A Property can have several Profiles, such as a live site and a staging copy. Each collects under its own `siteId`. A fresh install starts with one Property and one Profile.

## Reports are of a Property

A report covers every Profile of the chosen Property: the scheduler builds one reporting cube per Property from the events of all its Profiles. See [[Reporting Cubes|v2-Reporting-Cubes]] and [[Data Model|v2-Data-Model#which-cube-a-profiles-data-goes-into]].

To break a report out by Profile, use the **Profile ID** (`siteId`) or **Profile Name** (`profileName`) dimension, or filter on `siteId`. In the REST API, `siteId` on a reports request filters to that Profile, and names its Property when `propertyId` is absent. See [[Metrics and Dimensions|v2-Metrics-and-Dimensions]].

## Where each tier is managed

The Property chooser above the navigation rail lists the Organization, the Properties you can see and their Profiles. Its **edit** and **add new** links open the screens below. **Settings** lists the same screens for the chosen Property; see [[Settings|v2-Settings#where-settings-are-set]].

| Screen | Capability | What it does |
|---|---|---|
| **Organization → Details** | `edit_settings` | The Organization's name |
| **Organization → Users** | `edit_users` | User accounts and their roles |
| The chooser's **add new** | `create_properties` | A new Property |
| **Property → Details** | `edit_sites` | Name, domain, description, attribution and e-commerce settings, and the Property's tracking tag settings. **Delete Property** is here, for `create_properties` |
| **Property → Access** | `edit_sites` | Which users can see the Property. See [Access](#access) |
| **Property → Goal event definitions**, **Custom dimensions**, **Data retention** | `edit_settings` | See [[Event Properties\|v2-Event-Properties#goal-events]], [[Custom Dimensions\|v2-Custom-Dimensions]], [[Data Retention\|v2-Data-Retention]] |
| **Profiles → Add profile** | `edit_sites` | A new Profile of the Property |
| A Profile's **Tracking tag**, **Observation settings** and **Details** tabs | `edit_sites` | Its tag and bundle; its **Page URLs**, **Campaign parameters** and **Privacy and exclusions** settings; its name and domain. **Delete Profile** is on **Details** |

A Profile's domain is checked against the page each beacon names; see [[Spam Detection|v2-Spam-Detection]].

From the command line, `cmd=add-site` adds a Profile under an existing Property (`propertyId=`) or under the live Property with its domain, creating a Property when there is none. See [[Command Line Interface|v2-Command-Line-Interface#add-site]].

## One live Property per domain

Only one live Property may have a domain. Domains are compared by host: case, a scheme, a port, a path and a leading `www.` are ignored, so `https://www.example.com/` and `example.com` are the same domain. Archived Properties and app Properties are not counted, and any number of archived Properties may share a domain.

- **Property → Details** and the chooser's **add new** refuse a domain a live Property has, naming that Property.
- A new Profile, from **Add profile**, `cmd=add-site` or `POST /v1/sites`, goes into the live Property with its domain's host.
- The schema update that adds the rule stops when two live Properties share a domain, and names them. Archive the ones to drop with `cmd=property id=<property id> --archive`, then run `cmd=core-update-schema` again.

## Access

Access is granted on **Property → Access**, and covers every Profile of the Property. Grants are stored per Profile: saving the Access screen writes the change to every Profile of the Property, archived ones included.

A user granted any one Profile of a Property can see the whole Property. An upgrade can leave the Profiles of one Property granted to different users; each of them sees the Property.

A grant matters only for the capabilities that need access to the Profile: `view_reports` and `edit_sites`. A user who is not an administrator is granted each Profile they add. A user with the `admin` role has access to every Property, and the Access screen shows them as always having it. See [[User Permissions|v2-User-Permissions]].

## Settings follow the hierarchy

A setting may be stored at the install, a Property or a Profile, as the setting allows. A value applies at the level it is saved at and below. A Profile with nothing stored inherits from its Property, then the install, then the code default. A stored `false` or empty value is used; it does not inherit.

| Settings | Levels |
|---|---|
| Tracking tag settings (`tracker_*`), **Campaign Parameter Names** (`campaignKeys`) | install, Property, Profile (`tracker_visitor_cookie_days` and `tracker_cookie_domain`: install and Property) |
| `attribution_lookback_days`, `campaignUtmParams`, `enableEcommerceReporting`, `currencyISO3`, `cube_retention_months` | install, Property |
| `excluded_ips`, `anonymize_ips`, `query_string_filters` | install, Profile |

`excluded_ips` and `anonymize_ips` cannot be set on a Property: set them on the install, or on each Profile. `query_string_filters` adds rather than inherits: a Profile's list is used together with the install's, including when the Profile's is empty. The **Scopes** column on [[Settings|v2-Settings#settings-reference]] lists every setting's levels, and [[Settings|v2-Settings#how-a-value-is-inherited]] describes the **Override** switch.

A collector reads no stored settings: every setting there has its value from `owa-config.php` or its default, at every level. See [[Server Roles|v2-Server-Roles#what-a-collector-reads]].

## Removing a Profile or a Property

Deleting either one archives it: the row gets an `archived_date`. Nothing else is deleted.

| | Deleting a Profile | Deleting a Property |
|---|---|---|
| What is archived | The Profile | The Property and every Profile under it |
| Tracking | Stops. A beacon for an archived Profile is refused like one for an unknown `siteId`. The Profile's tracking bundle is deleted at once | Stops for each of its Profiles. Their tracking bundles are deleted at once |
| Lists, chooser and settings | The Profile is no longer listed. A user granted it no longer has access through it | The Property is no longer listed |
| Kept | Access grants, stored settings, and every event it collected. Cube builds of its Property still include those events | The same, and the Property's reporting cube |
| Its Property | Unchanged. A Property whose last Profile is deleted stays, with no Profiles, and new ones can be added to it | — |
| Its domain | — | Free for another Property. A new Profile for the domain goes into the live Property with that domain, or a new Property |

`cmd=property` archives and restores a Property from the command line:

```
php cli.php cmd=property id=<property id> --status
php cli.php cmd=property domain=example.com --archive
php cli.php cmd=property id=<property id> --restore
```

`--archive` does what **Delete Property** does. `--restore` makes the Property live again with the Profiles archived with it, and publishes their tracking bundles. A Profile deleted on its own before the Property stays archived. Grants and settings come back with them. A restore is refused while another live Property has the domain. Each says what it changed, and running one again changes nothing.

`--status` prints the Property, whether it is live or archived, its Profiles and its cube, and changes nothing. When `domain=` matches more than one Property, live or archived, each is printed and nothing is done: name one with `id=`. An app Property has no domain, and is named with `id=`. See [[Command Line Interface|v2-Command-Line-Interface#property]].

There is no restore screen. A Profile deleted on its own is restored by clearing `archived_date` on its row in `owa_site`; its tracking bundle is published again by `cmd=publish-trackers`.

## Related

- [[User Permissions|v2-User-Permissions]]: roles, capabilities and Property access
- [[Settings|v2-Settings]]: every setting and the levels it may be stored at
- [[Tracking Tag|v2-Tracking-Tag]]: a Profile's tracking bundle
