> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[REST API]].

An application password lets a script or another application use OWA's [[REST API|v2-REST-API]] as you, without your login password. You can have any number of them, each with its own name, and revoke each one separately.

## The Application Passwords Screen

Select **Settings**, then **Application passwords** under **My preferences**. Every signed-in user has this screen.

![The Application Passwords screen with three passwords, one of them never used](images/v2/application-passwords/list.png)

| Control | What it does |
|---|---|
| **Add Application Password** | Opens the dialog that makes one. See [Making one](#making-one) |
| **Name**, **Access** | What the password is called, and what it may do |
| **Created**, **Last used**, **From** | When it was made, when it was last used, and the IP address that used it. **Last used** is updated at most once a minute |
| **Revoke** | Asks **Revoke this application password?**, then deletes it. Anything using it is refused from its next request |

The screen also shows how a script sends the password; see [[REST API|v2-REST-API#authentication]].

## Making One

**Add Application Password** opens **Add an application password**.

![The Add an application password dialog, filled in](images/v2/application-passwords/add-dialog.png)

| Control | What it does |
|---|---|
| **Name** | What will use it, so you know which one to revoke later. Required |
| **Access** | **Read only** or **Read and write**. **Read only** is the default |
| **Your password** | The password you sign in with |
| **Create** | Makes the password and shows it in the dialog, with **Copy**. Copy it, then select **Done** |

<!-- BEGIN GENERATED: app-password-access -->

| Access | `scope=` | Allows |
|---|---|---|
| **Read only** | `read` | `GET` and `HEAD` requests |
| **Read and write** | `full` | Every request the user's role allows |

<!-- END GENERATED: app-password-access -->

**The password is shown once.** Neither you nor an administrator can see it again: if you lose it, revoke it and make another.

A password does not expire. It acts with your current role, so a change of role applies to it from its next request. It works on REST API requests only: OWA's screens need you to sign in.

OWA emails your account's address, **An application password was made for your account**, with the password's name, its access, when it was made and from where, and a link that revokes it. The email does not contain the password. When the email cannot be sent, your [[bell|v2-Notifications]] shows **An application password,** *name***, was made for your account.** instead.

## Revoking One From the Email

The link in the email works without signing in. It opens **Revoke an application password**, which asks **Revoke** *name***? Anything using it stops working immediately.** Only the **Revoke** button revokes the password: opening the link changes nothing.

## Passwords and Your Account

| When | What happens to your application passwords |
|---|---|
| You change or reset your password | They keep working. An account that has any gets **Your password was changed. Review your** *n* **application passwords.** in its bell |
| An administrator deletes your account | They are revoked |
| An operator changes `OWA_AUTH_KEY` or `OWA_AUTH_SALT`, including with [`reset-secrets`](v2-Command-Line-Interface#reset-secrets) | Every application password stops working. Each user has to make new ones |

An administrator sees and revokes your passwords on your **Edit user profile**; see [[User Accounts|v2-User-Accounts#editing-a-user]]. An administrator cannot make one for you on the web screens.

## From the Command Line

| Command | What it does |
|---|---|
| [`app-password-create`](v2-Command-Line-Interface#app-password-create) | Makes a password for any user and prints it once, without asking for a password. `scope=full` for **Read and write**. The account is emailed as above |
| [`app-password-list`](v2-Command-Line-Interface#app-password-list) | Lists a user's passwords, with their ids |
| [`app-password-revoke`](v2-Command-Line-Interface#app-password-revoke) | Revokes one by id, or every one of the user's with `--all` |

```bash
php cli.php cmd=app-password-create user=<user name> name="Nightly export"
```

## Settings

Both are install-wide, under **REST API** on **Settings → Server configuration → General**.

> The table below is generated from the code. To change it, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: settings-rest_api -->

**REST API**

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `app_passwords_enabled` | `true` | boolean | install | database | **Allow Application Passwords** — Whether REST API requests can authenticate with an application password, which each user makes under My Preferences. Off refuses every one; the passwords are kept and work again when it is turned back on. |
| `app_passwords_require_https` | `true` | boolean | install | database | **Application Passwords Need HTTPS** — Whether an application password is refused on a request that did not arrive over HTTPS. Turn off only on a development install without TLS. |

<!-- END GENERATED: settings-rest_api -->

## Roles and Permissions

| To | Who |
|---|---|
| Make, see and revoke your own application passwords | Every signed-in user |
| See and revoke another user's | Administrators |

## Changes from 1.x

2.0 does not accept the 1.x API key or request signature. An integration that called the 1.x API with a key, such as a WordPress plugin making server-side calls, needs an application password instead; see [[REST API|v2-REST-API#authentication]].
