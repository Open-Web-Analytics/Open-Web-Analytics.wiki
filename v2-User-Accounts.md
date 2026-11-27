> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

Every user account belongs to the Organization. An account has a user name, a name, an email address and a role. What the role allows is on [[User Permissions|v2-User-Permissions]].

## The Users screen

Select **Settings**, then **Users** under **Organization**. The screen needs the `edit_users` capability, which only `admin` holds by default.

**User Roster** lists every account with its **User ID**, **Real Name** and **Role**, with **Edit** and **Delete** links.

## Adding a user

1. On **Users**, select **Add New User**.
2. Fill in the form, **Add a new user profile**.
3. Select **Save**.

| Field | |
|---|---|
| **User Name** | Required. Not in use by another account. It cannot contain a space or any of `;` `'` `"` `\|` `(` `)`; the list is the `user_id_illegal_chars` setting. It cannot be changed later. |
| **Real Name** | Optional. Shown on the user list. |
| **Role** | `admin`, `analyst` or `viewer`: every role the `capabilities` setting names except `everyone`. **The field starts at `admin`.** See [[User Permissions\|v2-User-Permissions#roles]]. |
| **E-mail Address** | Required. Not in use by another account. Password resets are sent to it. |

The form has no password field. Nobody can sign in to the account until its owner sets a password. OWA emails the user an invitation, **OWA User Account Setup**, with their user name and a link to set a password. **The link works for 7 days.**

| Message | Meaning |
|---|---|
| **User added.** | The account was made and the invitation sent. |
| **User added, but the invitation email was not sent. Check the mail settings and the error log, then send the user a password reset from the login screen.** | The account was made. Once mail works, enter the user's address under **Forgot your password?**; see [Resetting a password](#resetting-a-password). |
| **That user name is already taken.** | Another account has the user name. |
| **A user with that email address already exists.** | Another account has the address. |
| **The user name contains characters that are not allowed.** | See **User Name** above. |
| **A user's role is one of: admin, analyst, viewer.** | The role is not one an account can have. |
| **The user was not added. The error log says why.** | The account could not be saved. |

A new user who is not an `admin` sees no Property until you grant one. See [Property access](#property-access).

From the REST API, [`POST base/v1/users`](v2-REST-API#post-basev1users) adds a user the same way, with `user_id`, `email_address`, `role` and `real_name`, and needs `edit_users`. Its response says in `invitation_sent` whether the invitation went. The command line has no command that adds a user.

## Editing a user

Select **Edit** beside the user. **Edit user profile** shows:

| Field | |
|---|---|
| **User Name** | Not editable |
| **Real Name** | Editable |
| **Role** | Editable. The new role applies from the user's next request |
| **E-mail Address** | Required, a valid address, and not another account's: **Enter a valid email address.** or **A user with that email address already exists.** |

**Save** shows **User profile saved.**

For the account the installer made, the screen shows only **User Name** and **E-mail Address**. Its name and role cannot be changed there.

Below the form:

- **Change Password** has the link **Change password for this user**. It opens the password reset form; enter the user's address there and they are emailed a reset link. You cannot set another user's password on this screen.
- **Application Passwords** lists the user's application passwords, with when each was made and last used, and from where. **Revoke** revokes one. See [[Application Passwords|v2-Application-Passwords#seeing-and-revoking-them]].

Users change their own name, email address and password on **User profile**; see [[User Permissions|v2-User-Permissions#your-own-account]].

## Deleting a user

Select **Delete** beside the user, then **Delete user** in the **Delete this user?** dialog. **User account deleted.** confirms it.

| | When the account is deleted |
|---|---|
| The account | Deleted. Its sessions stop working at their next request |
| Its Property access | Removed from every Property |
| Its application passwords | Revoked |
| Its custom reports and funnels | Kept. Administrators still see them, and a shared one stays in everyone's list |

**A new account given the same user name becomes the author of those custom reports and funnels.**

You cannot delete your own account. The list has no **Delete** for the first account, the one the installer made.

From the REST API: [`DELETE base/v1/users/<user_id>`](v2-REST-API#delete-basev1usersuser_id), with `edit_users`.

## Property access

`admin` accounts have every Property. Other roles see only the Properties they are granted on **Property → Access**. See [[User Permissions|v2-User-Permissions#property-access]], and [`POST base/v1/siteUsers`](v2-REST-API#post-basev1siteusers) for the REST API.

## Signing in

The **Login** form asks for **User name** and **Password**. **Forgot your password?** below it opens the password reset form.

After you sign in, OWA opens the page that sent you to the login form, or else the `start_page` setting's screen. A page that changes something is not reopened; you start again from the screen that offered it.

A wrong user name or password shows **Login failed** and **The user name or password is incorrect.** The message is the same for an account that does not exist. **OWA does not lock an account or slow down sign-in after repeated wrong passwords.** To limit attempts, do it at the web server or a proxy in front of OWA.

### "This form is no longer valid"

OWA refuses a login form with **The login form expired. Sign in again.** when:

| Cause | |
|---|---|
| The form was open too long | It lasts at least `nonce_expiration_period` (2 hours by default) and at most twice that |
| It was submitted from another browser, or from a page on another site | The form works only in the browser that opened it |
| The browser does not keep cookies for OWA | Allow cookies for OWA's address |

The form is drawn again with your user name filled in. Submit it again.

## Sessions

A session lasts 48 hours from sign-in. A request made with less than 24 hours left renews it for 48 hours from that request. A session left unused ends between 24 and 48 hours after its last request.

| Ends | Which sessions |
|---|---|
| **Logout** in the account menu | Every session of the account, on every device |
| A password change, by any route | Every session of the account. Sign in again with the new password |
| Deleting the account | Every session of the account |
| [`reset-secrets`](v2-Command-Line-Interface#reset-secrets) | Every session of every account |

A logout link from anywhere but OWA's own pages asks first: **Do you want to log out?**, with **Log out**, **Return to the previous screen** and **Stay signed in**.

## Passwords

A password must be at least 6 characters. There is no other rule.

### Changing your own

On **User profile**, enter your current password and the new one twice under **Change password**, then select **Save Profile**. See [[User Permissions|v2-User-Permissions#your-own-account]]. This ends every session of the account. Sign in with the new password.

### Resetting a password

1. On the **Login** form, select **Forgot your password?**.
2. On **Reset your password**, enter the account's **Email address** and select **Send reset link**.
3. Open the link in the email, **Your New OWA Password**. **The link works for 24 hours.**
4. On **Set your password**, enter the **New password** twice and select **Save new password**.
5. Sign in with the new password: the login form says **Log in with your new password.**

Step 2 always answers **If an account exists for** *address***, password reset instructions have been sent to it.**, whether or not an account has that address.

| Case | What happens |
|---|---|
| A second request within 15 minutes of a reset email | No email is sent. One reset email per account every 15 minutes |
| A reset requested while an earlier link is unused, an invitation's included | The earlier link stops working |
| A link that has already set a password | **Save new password** refuses it with **The password reset link is not valid.** |
| An expired link | It opens the login form with **This link has expired** and **A link to set a password works for a limited time. Use "Forgot your password?" to get a new one.** |
| The password is changed on **User profile** or with `change-password` | An outstanding link stops working |

The same **Set your password** page is where a new user sets their first password from the invitation.

### An administrator who cannot sign in

On the server, [`change-password`](v2-Command-Line-Interface#change-password) sets any account's password:

```bash
php cli.php cmd=change-password user=<user name> password='<new password>'
```

It needs no email, and ends the account's sessions.

### Application passwords

The REST API takes an [[application password|v2-Application-Passwords]]. Application passwords keep working after a password change. An account that has any gets **Your password was changed. Review your** *n* **application passwords.** in its bell.

## The first admin account

The installer makes the first account, with the `admin` role, from **Admin User Name**, **Email Address** and **Password** in the wizard, or `user_id`, `email_address` and `password` for `cmd=install`. No invitation is sent. See [[Installation|v2-Installation#your-first-property]] and [[Installing from the command line|v2-Installation#installing-from-the-command-line]].

The **Users** list shows it with the **Real Name** `default admin`.

## Emails about an account

| Email | Sent to | When |
|---|---|---|
| **OWA User Account Setup** | The new user | Their account is added. Their user name, the link to set a password (7 days) and the address to sign in at |
| **Your New OWA Password** | The account's address | A reset is requested for it. The link to set a password (24 hours) |
| **Password Change Complete** | The account's address | A password is set with a link from either email above. The date and the IP address it was set from |
| **An application password was made for your account** | The account's address | An application password is made for it. See [[Application Passwords\|v2-Application-Passwords#making-one]] |
| Automatic update notices | `admin_notice_email`, or every `admin` account's address while that is empty | See [[Notifications\|v2-Notifications#automatic-update-notices]] |

A password changed on **User profile** or with `change-password` sends no email.

Links in these emails are built from the public URL, `OWA_PUBLIC_URL`. OWA sends mail with PHP's `mail()` unless it is set to use an SMTP server with the `OWA_MAILER_*` constants: see [[Configuration|v2-Configuration#setting-a-config-only-setting]] and the `mailer-*` rows of [[Settings|v2-Settings#base]]. A message that is not sent is logged as `Mail with the subject '<subject>' was not sent:` and the reason.

## Related

- [[User Permissions|v2-User-Permissions]]: roles, capabilities, Property access and your own account
- [[Application Passwords|v2-Application-Passwords]]: REST API credentials
- [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]]: where accounts and access belong
- [[REST API|v2-REST-API]]: the `users` and `siteUsers` routes

## Changes from 1.x

- **Logout** ends every session of the account, on every device. 1.x cleared only the browser's own cookie.
- Invitation and reset links expire, after 7 days and 24 hours. A link sent by 1.x no longer works; request a reset.
