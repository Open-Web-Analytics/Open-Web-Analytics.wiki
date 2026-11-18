> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[User Permissions|User-Permissions]].

What a user may do follows from their **role**. A role is a list of **capabilities**, and every screen, command and REST route names the capability it requires. Some capabilities are held only on the Properties the user has been given access to.

## How a request is checked

1. The request names an action (`do=`, a CLI `cmd=` or a REST route), and OWA builds that action's controller.
2. When the `everyone` role holds the controller's capability, the request goes ahead without signing in.
3. Otherwise the user is authenticated: by the session cookie, or on the REST API by an [[application password|v2-Application-Passwords]]. A request that is not signed in goes to the login form, or gets a 401 from the REST API.
4. The user's role must hold the capability. A capability that needs access to the Profile is also checked against the Profile or Property the request is about.
5. A signed-in user who fails either check sees **Your account does not have access to this page.**

A user with the `admin` role holds every capability, on every Property, whatever the `capabilities` setting says.

The CLI runs every command as an administrator. Who can run `cli.php` is controlled by file permissions: see [[File System Permissions|v2-File-System-Permissions]].

## Roles

| Role | Who |
|---|---|
| `admin` | Administrators. Access to every Property |
| `analyst` | Reports, including e-commerce reports, on the Properties they are granted |
| `viewer` | Reports on the Properties they are granted |
| `everyone` | Every request, signed in or not |

A role is chosen for each user on **Settings → Organization → Users**, which needs `edit_users`. The role list there is every role the `capabilities` setting names.

## Capabilities

These are the defaults. **Needs access to the Profile** means the user holds the capability only on Properties they have been granted; see [Property access](#property-access).

> The table below is generated from the code. To change it, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: capabilities -->

| Capability | Roles that have it by default | Needs access to the Profile |
|---|---|---|
| `install_schema` | `admin`, `analyst`, `viewer`, `everyone` | No |
| `view_site_list` | `admin`, `analyst`, `viewer` | No |
| `view_reports` | `admin`, `analyst`, `viewer` | Yes |
| `view_reports_ecommerce` | `admin`, `analyst` | Yes |
| `edit_settings` | `admin` | No |
| `edit_sites` | `admin` | Yes |
| `edit_users` | `admin` | No |
| `edit_modules` | `admin` | No |
| `edit_reports` | `admin` | No |
| `edit_own_email` | `admin` | No |

<!-- END GENERATED: capabilities -->

| Capability | Allows |
|---|---|
| `install_schema` | The installer. Held by `everyone` |
| `view_site_list` | What any signed-in user needs: the reporting home, your own **User profile** and **Application passwords**, the custom reports list, notifications and the `sites` REST route |
| `view_reports` | Reading reports, Realtime and recordings of a Property, and the `reports` REST route |
| `view_reports_ecommerce` | The **Ecommerce** section of the report navigation. It is not checked when an e-commerce report is opened by its URL, which needs only `view_reports` |
| `edit_settings` | **Server configuration → General**, **Data retention**, **GeoIP** and **AWS SQS**, the Organization's details, and a Property's goal event definitions, custom dimensions and reporting retention |
| `edit_sites` | Adding, editing and deleting Properties and Profiles, a Property's **Access** screen, and a Profile's tracking tag and observation settings |
| `edit_users` | **Users**: adding, editing and deleting user accounts, and revoking another user's application passwords |
| `edit_modules` | **Modules**, **Reporting cubes** and **System health**, and the maintenance commands |
| `edit_reports` | Creating, editing and deleting custom reports and funnels |
| `edit_own_email` | Changing the email address on your own account |

Which custom reports a user sees in the list also depends on who made them and whether they are shared. See [[Reports|v2-Reports#capabilities]].

## Property access

Access is granted per Property, on **Property → Access** (`edit_sites`). It covers every Profile of the Property. A user granted any one Profile of a Property, as an upgraded install can have, sees the whole Property. See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles#access]].

The capabilities checked against access are those in `capabilitiesThatRequireSiteAccess`: `view_reports`, `view_reports_ecommerce` and `edit_sites` by default. A user's other capabilities hold on every Property. An `analyst` with no grants can sign in and sees no Property.

## Changing roles and capabilities

The `capabilities` and `capabilitiesThatRequireSiteAccess` settings are **config only**: they are read from `owa-config.php` and never from the database, and no screen changes them. `owa-config.php` is included from inside the settings object, so `$this` there is that object.

Add a capability to a role, creating the role if it does not exist:

```php
// Analysts may add and edit Properties and Profiles, on the Properties they are granted.
$this->addCapabilityToRole( 'analyst', 'edit_sites' );

// A new role.
$this->addCapabilityToRole( 'editor', [ 'install_schema', 'view_site_list', 'view_reports', 'edit_reports' ] );
```

The third argument, `true`, also adds the capability to `capabilitiesThatRequireSiteAccess`; pass a single capability with it, not a list. `edit_sites` is already there.

Take a capability away, or replace a role's list, by setting the whole array:

```php
$caps = $this->get( 'base', 'capabilities' );
$caps['analyst'] = array_values( array_diff( $caps['analyst'], [ 'view_reports_ecommerce' ] ) );
$this->set( 'base', 'capabilities', $caps );
```

A capability given to `everyone` is held by every request without signing in, on every Property. Giving `everyone` `view_site_list` and `view_reports` makes every Property's reports public.

1.x's `removeCapabilityFromRole()` does not exist in 2.0.

## Your own account

Any signed-in user can open **Profile** in the account menu, or **My preferences → User profile** in Settings. It shows:

| Field | Editable |
|---|---|
| **Username** | No. Custom reports and access grants are stored against it |
| **Role** | No: **Your role cannot change it; ask an administrator.** |
| **Name** | Yes |
| **Email address** | With `edit_own_email` only. Password resets are sent there. Without it, a change is refused with **Your role cannot change the account email address.** |
| **Change password** | Yes, with the current password |

Changing or resetting a password ends every session of that user. Each user also makes their own application passwords for the REST API under **My preferences → Application passwords**.

Other people's accounts are edited on **Settings → Organization → Users**, which needs `edit_users`.

## Related

- [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]]: the hierarchy access is granted on
- [[Application Passwords|v2-Application-Passwords]]: REST API credentials, and read-only access
- [[Settings|v2-Settings]]: `capabilities` and the other config-only settings
