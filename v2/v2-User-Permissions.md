> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[User Permissions|User-Permissions]].

A request is checked against two things:

- **Capabilities**: may this user do this kind of thing? A user's **role** is a list of capabilities, and every screen, command and REST route names the capability it requires.
- **Property access**: may this user touch this Property? Each user has an access list of Properties. An administrator has every Property.

A request about a Property needs both: the capability, and the Property on the access list. This covers a Property's screens, its Profiles, its reports and custom reports, its goal event definitions, custom dimensions and data retention, its funnels, and its recordings and heatmaps. A request about no Property, such as **Users**, the server configuration screens, the Organization's details or your own profile, needs only the capability.

## How a request is checked

1. The request names an action (`do=`, a CLI `cmd=` or a REST route), which requires a capability.
2. When the `everyone` role holds that capability, the request goes ahead without signing in.
3. Otherwise the user is authenticated: by the session cookie, or on the REST API by an [[application password|v2-Application-Passwords]]. A request that is not signed in goes to the login form, or gets a 401 from the REST API.
4. The user's role must hold the capability.
5. When the request is about a Property, the Property must be on the user's access list. A request names its Property by `propertyId`, by the `siteId` of one of its Profiles, or by the id of something that belongs to it, such as a goal event definition or a custom report. A request naming a `siteId` that is no Profile, or two different Properties, is refused, administrator or not.
6. A signed-in user who fails either check sees **Your account does not have access to this page.**

A user with the `admin` role holds every capability and has every Property, whatever the `capabilities` setting says.

The CLI runs every command as an administrator. File permissions control who can run `cli.php`: see [[File System Permissions|v2-File-System-Permissions]].

## Roles

| Role | Who |
|---|---|
| `admin` | Administrators. Access to every Property |
| `analyst` | Reports on the Properties they are granted. By default the same capabilities as `viewer` |
| `viewer` | Reports on the Properties they are granted |
| `everyone` | Every request, signed in or not. Not a role a user account can have |

A role is chosen for each user on **Settings → Organization → Users**, which needs `edit_users`. The role list there is every role the `capabilities` setting names except `everyone`. Adding or editing a user with any other role is refused with **A user's role is one of: %s.**

## Capabilities

These are the defaults.

> The table below is generated from the code. To change it, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: capabilities -->

| Capability | Roles that have it by default |
|---|---|
| `install_schema` | `admin`, `analyst`, `viewer`, `everyone` |
| `view_site_list` | `admin`, `analyst`, `viewer` |
| `view_reports` | `admin`, `analyst`, `viewer` |
| `edit_settings` | `admin` |
| `edit_sites` | `admin` |
| `create_properties` | `admin` |
| `edit_users` | `admin` |
| `edit_modules` | `admin` |
| `edit_reports` | `admin` |
| `edit_own_email` | `admin` |

<!-- END GENERATED: capabilities -->

| Capability | Allows |
|---|---|
| `install_schema` | The installer. Held by `everyone` |
| `view_site_list` | What any signed-in user needs: the reporting home, your own **User profile** and **Application passwords**, the custom reports list, notifications and the `sites` REST route |
| `view_reports` | Reading reports, e-commerce reports included, Realtime and recordings of a Property, and the `reports` REST route |
| `edit_settings` | **Server configuration → General**, **Data retention**, **Updates**, **GeoIP** and **AWS SQS**, the Organization's details, and a Property's goal event definitions, custom dimensions and reporting retention |
| `edit_sites` | Managing a Property the user has been given: its details, its **Access** screen, adding, editing and deleting its Profiles, and a Profile's tracking tag and observation settings |
| `create_properties` | Creating and deleting Properties: the Property chooser's **add new**, **Delete Property**, and adding a Profile on the web or through `POST base/v1/sites` when that makes a new Property. A user who is not an administrator is granted each Profile they add, and so its Property |
| `edit_users` | **Users**: adding, editing and deleting user accounts, and revoking another user's application passwords |
| `edit_modules` | **Modules**, **Reporting cubes** and **System health**, and the maintenance commands |
| `edit_reports` | Creating, editing and deleting custom reports and funnels |
| `edit_own_email` | Changing the email address on your own account |

Which custom reports a user sees in the list also depends on who made them and whether they are shared. See [[Reports|v2-Reports#capabilities]].

## Property access

Access is granted per Property, on **Property → Access** (`edit_sites`), and covers every Profile of the Property. A user granted any one Profile of a Property, as on an upgraded install, sees the whole Property. See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles#access]].

Access is checked whatever the capability: `edit_settings` on a Property's goal event definitions, `edit_reports` on its custom reports and `edit_sites` on its Profiles all need the Property on the access list. Access alone grants nothing: a user given a Property whose role lacks `view_reports` cannot open its reports.

An `analyst` with no grants can sign in and sees no Property. The Property chooser and the Property and Profile entries in the Settings column list only Properties on the user's access list. A Property with no Profile at all, live or archived, cannot be granted to anyone, and is open to anyone holding `create_properties`.

## Changing roles and capabilities

The `capabilities` setting is **config only**: no screen changes it. `OWA_ROLE_CAPABILITIES` in `owa-config.php` adds capabilities to the roles OWA ships, as role => list of capabilities:

```php
// Analysts may create Properties, manage the ones they are granted, and build custom reports.
define( 'OWA_ROLE_CAPABILITIES', [ 'analyst' => [ 'create_properties', 'edit_sites', 'edit_reports' ] ] );
```

- **It only adds.** Nothing can be taken away from a role; give the user a lower role instead.
- **A role must exist.** No role can be created. A role the constant names that OWA does not have, or a value that is not a list of capability names, stops OWA: every request is refused with HTTP 503 and the error log says `OWA_ROLE_CAPABILITIES names the role %1$s, which does not exist. The roles are %2$s.`
- **Property access is unchanged.** The constant gives capabilities, not Properties. `edit_sites` given to `analyst` is used on the Properties they are granted.
- **`edit_sites` does not create or delete a Property.** A role that should needs `create_properties` as well.

A capability given to `everyone` is held by every request without signing in, on every Property:

```php
// Every Property's reports are public.
define( 'OWA_ROLE_CAPABILITIES', [ 'everyone' => [ 'view_site_list', 'view_reports' ] ] );
```

## Your own account

Any signed-in user can open **Profile** in the account menu, or **My preferences → User profile** in Settings. It shows:

| Field | Editable |
|---|---|
| **Username** | No |
| **Role** | No: **Your role cannot change it; ask an administrator.** |
| **Name** | Yes |
| **Email address** | With `edit_own_email` only. Password resets are sent there. Without it, a change is refused with **Your role cannot change the account email address.** |
| **Change password** | Yes, with the current password |

Changing or resetting a password ends every session of that user. Each user makes their own application passwords for the REST API under **My preferences → Application passwords**.

Other people's accounts are edited on **Settings → Organization → Users**, which needs `edit_users`.

## Related

- [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]]: the hierarchy access is granted on
- [[Application Passwords|v2-Application-Passwords]]: REST API credentials, and read-only access
- [[Settings|v2-Settings]]: `capabilities` and the other config-only settings

## Changes from 1.x

- 1.x's `$this->addCapabilityToRole()` in `owa-config.php` stops OWA; see [[Configuration|v2-Configuration#a-file-that-uses-this]]. `removeCapabilityFromRole()` does not exist.
- 1.x checked only `view_reports` and `edit_sites` against the user's sites, as a setting listed them. Every request about a Property checks the access list, whatever its capability, and there is no such setting.
- `view_reports_ecommerce`, a 1.x capability, is ignored with a notice: `OWA_ROLE_CAPABILITIES names %s, which OWA no longer has; ignored. Remove it from owa-config.php.`
