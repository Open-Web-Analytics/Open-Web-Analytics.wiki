> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Organizations, Properties and Profiles|Organizations-Properties-and-Profiles]].

OWA organizes what it tracks in three tiers.

| Tier | What it is |
|---|---|
| **Organization** | The top of the hierarchy. An installation has one, and every Property and user account belongs to it |
| **Property** | A website. Reports are of a Property |
| **Observation Profile** | One way a Property is tracked, with its own tracking id and [[tracking tag\|v2-Tracking-Tag]]. A Property can have several, such as a live site and a staging copy |

A report covers every Profile of its Property. To see the Profiles separately, add the **Profile Name** dimension to a report, or filter on it.

## The Property Chooser

The chooser in the header, beside the logo, shows the Organization and the current Property. Select it to open the list of Properties. On a narrow screen it is in the menu that the header's menu button opens.

![The Property chooser open: the Organization column, and the Properties column with add new](images/v2/organizations-properties-and-profiles/chooser.png)

| Control | What it does |
|---|---|
| A Property | Opens its **Dashboard**. Each Property is listed with its domain. Only the Properties you have access to are listed |
| **edit** beside the Organization | Opens **Organization Details**: the Organization's **Name**, and **Save Organization** |
| **edit** beside a Property | Opens its [Property Details](#property-details) |
| **add new** | At the top of the **Properties** column. Opens **New Property**, the same form for a new Property |

**edit** shows when the pointer is over the row or the row has the keyboard focus; on a touch screen or a narrow one it is always shown.

## Property Details

Select **Settings → Property → Details**.

![Property Details for a store's website](images/v2/organizations-properties-and-profiles/property-details.png)

| Control | What it does |
|---|---|
| **Name** | What the Property is called |
| **This Property is** | **A website**. Chosen when the Property is made, and cannot be changed |
| **Domain** | The website's domain, which tracking requests are accepted from. Required. See [One live Property per domain](#one-live-property-per-domain) |
| **Description** | Optional |
| **Attribution lookback (days)**, **Read utm_ Campaign Parameters**, **Campaign Parameter Names** | How sessions are attributed. See [[Channels and Attribution\|v2-Channels-and-Attribution]] and [[Campaign Tracking\|v2-Campaign-Tracking]] |
| **e-commerce Reporting**, **Currency** | See [[Ecommerce Tracking\|v2-Ecommerce-Tracking]] |
| The tracking tag settings | The defaults for every Profile of the Property. See [[Tracking Tag\|v2-Tracking-Tag]] |
| **Save Property** | Saves the form |
| **Delete Property** | Asks **Delete this Property?**, then deletes it. See [Deleting a Profile or a Property](#deleting-a-profile-or-a-property) |

A setting saved on a Property applies to all of its Profiles, unless a Profile saves its own. See [[Settings|v2-Settings#how-a-value-is-inherited]].

### One Live Property per Domain

`https://www.example.com/` and `example.com` are the same domain: letter case, the scheme, a port, a path and a leading `www.` are ignored. **Save Property** refuses a domain another live Property has, and names that Property.

## Access

Select **Settings → Property → Access**. It sets which users can see the Property.

![Property Access Management, with one analyst granted and the administrators always granted](images/v2/organizations-properties-and-profiles/property-access.png)

| Control | What it does |
|---|---|
| **Filter by name, login or role** | Narrows the list as you type |
| Checkbox | Grants the user the Property, or takes it away. An administrator's box is always ticked and cannot be changed |
| **Save Users** | Saves the grants |

A grant covers every Profile of the Property. What a granted user can do there is set by their role; see [[User Permissions|v2-User-Permissions]].

## Observation Profiles

**Settings → Profiles** lists the current Property's Profiles, with **Add profile** below them. A Profile opens on its tabs: **Tracking tag** (see [[Tracking Tag|v2-Tracking-Tag]]), **Observation settings** (see [[Settings|v2-Settings#a-profiles-page]]) and **Details**.

### Adding a Profile

**Add profile** opens **New Observation Profile**.

![The New Observation Profile form, adding a Profile to an existing Property](images/v2/organizations-properties-and-profiles/profile-add.png)

| Control | What it does |
|---|---|
| **Property:** | The Property the Profile belongs to, or **— a new Property —** |
| **New Property Name:** | The name of the new Property. Shown when **— a new Property —** is chosen |
| **This Profile observes:** | **A website** or **An app** |
| **Domain:** | For a website: its domain. Required |
| **App ID:** | For an app: its bundle id or package name, such as `com.example.myapp`. Required |
| **Description:** | Optional |
| **Save Profile** | Adds the Profile and opens its tracking tag |

A Profile for a domain that a live Property has goes into that Property. From the command line, [`add-site`](v2-Command-Line-Interface#add-site) adds a Profile.

### A Profile's Details

![Profile Details, with the tracking id, its Property and the Delete Profile button](images/v2/organizations-properties-and-profiles/profile-details.png)

| Control | What it does |
|---|---|
| **Tracking ID:**, **Property:** | The Profile's tracking id, and the Property it belongs to. Not editable |
| **Profile Name:** | What the Profile is called in Settings and in the **Profile Name** dimension |
| **Description:** | Optional |
| **Save Profile** | Saves the form |
| **Delete Profile** | Asks **Delete this Observation Profile?**, then deletes it. See [Deleting a Profile or a Property](#deleting-a-profile-or-a-property) |

## Deleting a Profile or a Property

| | Deleting a Profile | Deleting a Property |
|---|---|---|
| Tracking | Stops for the Profile | Stops for every Profile of the Property |
| What it collected | Kept, in its Property's reports | Kept. The Property is no longer listed |
| What is left | The Property, which can have new Profiles added | Nothing. Its domain is free for another Property |

No screen restores either. An operator restores a Property, with the Profiles deleted with it, with [`cmd=property`](v2-Command-Line-Interface#property):

```bash
php cli.php cmd=property domain=example.com --status
php cli.php cmd=property id=<property id> --restore
```

`--restore` is refused while another live Property has the domain. A Profile deleted on its own stays deleted.

## Roles and Permissions

| To | Who |
|---|---|
| Use a Property's reports | Users granted the Property, and administrators |
| Edit a Property's details, its access and its Profiles | Administrators |
| Add or delete a Property | Administrators |
| Edit the Organization's details | Administrators |

An installation can let other roles do these; see [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

- A 1.x site is an Observation Profile in 2.0, and reports are of the Property it belongs to.
- Access is granted per Property, and covers all of its Profiles. A user granted any one Profile of a Property in 1.x sees the whole Property.
- The upgrade stops when two live sites share a domain, and names them. Delete the ones you do not want with `cmd=property id=<property id> --archive`, then run `cmd=core-update-schema` again.
