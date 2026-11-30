> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[User Permissions|User-Permissions]].

What a user can do is set by their **role**. Which Properties they can do it on is set by their **Property access**. Anything about a Property needs both: a role that allows it, and access to the Property.

## Roles

| Role | Who |
|---|---|
| `admin` | Administrators. Everything, on every Property |
| `analyst` | Reports on the Properties they are granted. By default the same as `viewer` |
| `viewer` | Reports on the Properties they are granted |
| `everyone` | Every visitor, signed in or not. No account has this role |

An administrator sets each user's role on the Users screen; see [[User Accounts|v2-User-Accounts#editing-a-user]].

## What Each Role Can Do

By default:

| | `admin` | `analyst`, `viewer` |
|---|---|---|
| Read the reports, Realtime, recordings and heatmaps of a Property | Every Property | The Properties they are granted |
| Open custom reports shared with them, and star favorites | Yes | Yes |
| Their own **User Profile**, **Application passwords** and notifications | Yes | Yes |
| Change their own email address | Yes | — |
| Build, edit and delete custom reports and funnels | Yes | — |
| Manage a Property: its details, access, Profiles and tracking tags | Yes | — |
| Add and delete Properties | Yes | — |
| A Property's goal event definitions, custom dimensions and data retention | Yes | — |
| **Server configuration**, the Organization's details, and **Users** | Yes | — |
| **Modules**, **Reporting cubes** and **System health** | Yes | — |

A user who tries something their role does not allow sees **Your account does not have access to this page.**

## Property Access

Access is granted per Property on **Property → Access**, and covers every Profile of the Property; see [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles#access]]. An `admin` has every Property.

A user with no Property granted can sign in, and sees no Property. Access alone grants nothing: a user given a Property sees its reports only if their role can read reports.

## Capabilities

A role is a list of capabilities. These are the defaults.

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
| `install_schema` | The installer |
| `view_site_list` | What every signed-in user needs: the reporting home, your own **User Profile** and **Application passwords**, and notifications |
| `view_reports` | Reading reports, Realtime, recordings and heatmaps, and the custom reports list and favorites |
| `edit_settings` | **Server configuration → General**, **Data retention**, **Updates**, **GeoIP** and **AWS SQS**; the Organization's details; a Property's goal event definitions, custom dimensions and data retention |
| `edit_sites` | Managing a Property: its **Details** and **Access** screens, adding, editing and deleting its Profiles, and a Profile's tracking tag and observation settings |
| `create_properties` | Adding and deleting Properties: the chooser's **add new**, **Delete Property**, and a Profile added with **— a new Property —** |
| `edit_users` | **Users**: adding, editing and deleting accounts, and revoking another user's application passwords |
| `edit_modules` | **Modules**, **Reporting cubes** and **System health** |
| `edit_reports` | Building, editing and deleting custom reports and funnels |
| `edit_own_email` | Changing the email address on your own **User Profile** |

A user who is not an `admin` and adds a Profile is granted it, and so its Property.

## Changing Roles and Capabilities

No screen changes the capabilities. An operator adds capabilities to a role with `OWA_ROLE_CAPABILITIES` in `owa-config.php`, as role => list of capabilities:

```php
// Analysts may add Properties, manage the ones they are granted, and build custom reports.
define( 'OWA_ROLE_CAPABILITIES', [ 'analyst' => [ 'create_properties', 'edit_sites', 'edit_reports' ] ] );
```

| Rule | |
|---|---|
| It only adds | Nothing can be taken away from a role. Give the user a lower role instead |
| The role must exist | No role can be created. A role OWA does not have, or a value that is not a list of capability names, stops OWA: every request is refused with HTTP 503, and the error log says `OWA_ROLE_CAPABILITIES names the role <role>, which does not exist. The roles are <roles>.` |
| It gives no Property | A role given `edit_sites` uses it on the Properties its users are granted |
| `edit_sites` does not add or delete a Property | A role that should needs `create_properties` as well |

A capability given to `everyone` is held by every visitor without signing in, on every Property:

```php
// Every Property's reports are public.
define( 'OWA_ROLE_CAPABILITIES', [ 'everyone' => [ 'view_site_list', 'view_reports' ] ] );
```

The command line runs every command as an administrator. Who can run `cli.php` is set by file permissions; see [[File System Permissions|v2-File-System-Permissions]].

## Changes from 1.x

- 1.x's `$this->addCapabilityToRole()` in `owa-config.php` stops OWA; use `OWA_ROLE_CAPABILITIES`. See [[Configuration|v2-Configuration#a-file-that-uses-this]].
- 1.x checked access to a site only for reading reports and editing sites. 2.0 checks the user's Property access for everything about a Property.
- `view_reports_ecommerce` is gone: `view_reports` covers e-commerce reports. Naming it in `OWA_ROLE_CAPABILITIES` logs `OWA_ROLE_CAPABILITIES names view_reports_ecommerce, which OWA no longer has; ignored. Remove it from owa-config.php.`
