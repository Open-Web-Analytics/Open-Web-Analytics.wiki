> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

Every user account belongs to the Organization and has a user name, a name, an email address and a role. What each role can do is on [[User Permissions|v2-User-Permissions]].

## The Users Screen

Select **Settings**, then **Users** under **Organization**.

![The User Roster, listing each account with its role and its Edit and Delete links](images/v2/user-accounts/users.png)

| Control | What it does |
|---|---|
| **Add New User** | Opens the form for a new account. See [Adding a user](#adding-a-user) |
| **Edit** | Opens the account's profile. See [Editing a user](#editing-a-user) |
| **Delete** | Deletes the account, after **Delete this user?**. See [Deleting a user](#deleting-a-user). Not shown beside your own account |

## Adding a User

**Add New User** opens **Add a new user profile**. Fill it in and select **Save**.

| Field | What it does |
|---|---|
| **User Name** | What the user signs in with. Required, and not in use by another account. It cannot contain a space or any of `;` `'` `"` `\|` `(` `)`, and cannot be changed later |
| **Real Name** | Optional. Shown on the Users screen |
| **Role** | What the user can do. Starts at `viewer`. See [[User Permissions\|v2-User-Permissions#roles]] |
| **E-mail Address** | Required, and not in use by another account. The invitation and password resets are sent to it |

The form has no password. OWA emails the new user an invitation, **OWA User Account Setup**, with their user name and a link to set their password. **The link works for 7 days.** When the invitation cannot be sent, the Users screen says so. Once mail works, the user can get a link with **Forgot your password?** on the login form.

A new user who is not an `admin` sees no Property until you grant one on **Property → Access**. See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles#access]].

## Editing a User

**Edit** opens **Edit user profile**.

![Edit user profile for an analyst, with the Change Password link and one application password](images/v2/user-accounts/user-edit.png)

| Control | What it does |
|---|---|
| **User Name** | Shown, not editable |
| **Real Name**, **Role**, **E-mail Address** | Editable. Select **Save**. A new role applies from the user's next request |
| **Change password for this user** | Opens the password reset form. Enter the user's address there and they are emailed a link to set a new password. You cannot set another user's password on this screen |
| **Application Passwords** | The user's application passwords: **Name**, **Access**, **Created**, **Last used** and **From**. **Revoke** revokes one. See [[Application Passwords\|v2-Application-Passwords]] |

The only `admin` account keeps the `admin` role: give another user the `admin` role first. Changing a user's address here sends no email and needs no password.

## Deleting a User

| When an account is deleted | |
|---|---|
| The account | Deleted. Its sessions stop working at their next request |
| Its access to Properties | Removed |
| Its application passwords | Revoked |
| Its custom reports and funnels that are not shared | Deleted, with every user's favorites of them |
| Its shared custom reports and funnels | Kept. The administrator who deleted the account becomes their author |
| Its own versions of shipped reports, its favorites, its notifications | Deleted |

A new account given the same user name starts with none of these. You cannot delete your own account, or the only `admin` account.

## Your Own Profile

Open **Profile** in the account menu at the top right, or **User profile** under **My preferences** in Settings. Every signed-in user has this screen.

![User Profile, with the name, email address and password fields](images/v2/user-accounts/my-profile.png)

| Control | What it does |
|---|---|
| **Username**, **Role** | Shown, not editable |
| **Name** | Your name, as others see it on the Users screen |
| **Email address** | Where password resets are sent. Only roles allowed to change it can edit it, by default `admin`; for the others it is shown with **Your role cannot change it; ask an administrator.** |
| **Current password** | Needed to change your email address or your password |
| **Change password** | The new password, twice. Leave both empty to keep your password. Changing it signs you out on every device |
| **Save Profile** | Saves your changes |

After you change your email address, OWA emails the previous address: **Your account email address was changed**, with the new address, the date and where it was changed from. If you did not make the change, ask an administrator to put the address back on **Edit user profile**.

Your [[application passwords|v2-Application-Passwords]] are under **Application passwords**, below **User profile**.

## Signing In

![The Login form](images/v2/user-accounts/login.png)

| Control | What it does |
|---|---|
| **User name**, **Password** | Your account's user name and password |
| **Login** | Signs you in, and opens the page that sent you to the form, or else the start page |
| **Forgot your password?** | Opens **Reset your password**. See [Resetting a password](#resetting-a-password) |

### Repeated Failed Sign-ins

**After 5 failed sign-ins within 15 minutes, OWA refuses every sign-in by that user name, or from that address, until 15 minutes after the last failure**, with the right password too. The user name is counted in any letter case and from any address. A successful sign-in or a password change clears the user name's count.

An operator changes the limits in `owa-config.php`:

| Constant | Default | What it sets |
|---|---|---|
| `OWA_LOGIN_THROTTLE_MAX_FAILURES` | `5` | The failures that refuse further sign-ins. `0` turns the limit off |
| `OWA_LOGIN_THROTTLE_WINDOW` | `900` | Seconds. How long failures are counted together, and how long sign-ins are refused after the last one |

### "This Form Is No Longer Valid"

**The login form expired. Sign in again.** means the form was refused. It is drawn again with your user name filled in: enter your password and select **Login**. It happens when:

- the form was open for more than about 2 hours (`OWA_NONCE_EXPIRATION_PERIOD`)
- it was submitted from another browser than the one that opened it
- the browser does not keep cookies for OWA

## Sessions

A sign-in lasts 48 hours, and using OWA in its last 24 hours renews it for another 48.

| Ends | Which sessions |
|---|---|
| **Logout** in the account menu | Every session of the account, on every device |
| A password change | Every session of the account |
| Deleting the account | Every session of the account |
| [`reset-secrets`](v2-Command-Line-Interface#reset-secrets) | Every session of every account |

A logout link from outside OWA's own pages asks **Do you want to log out?** first.

## Passwords

A password is at least 6 characters and at most 72 bytes. An accented or non-Latin letter takes 2 to 4 bytes.

### Resetting a Password

1. On the login form, select **Forgot your password?**.
2. On **Reset your password**, enter the account's **Email address** and select **Send reset link**.
3. Open the link in the email, **Your New OWA Password**. **The link works for 24 hours.**
4. On **Set your password**, enter the **New password** twice and select **Save new password**.
5. Sign in with the new password.

| Case | What happens |
|---|---|
| A second request within 15 minutes | No email is sent. An account gets one reset email every 15 minutes |
| A new request while an earlier link is unused | The earlier link, or the invitation's, stops working |
| A link that is used or has expired | Refused. Request a new one with **Forgot your password?** |

A new user sets their first password on the same **Set your password** page, from the invitation.

Application passwords keep working after a password change. An account that has any gets a notice in its [[bell|v2-Notifications]] to review them.

### An Administrator Who Cannot Sign In

On the server, [`change-password`](v2-Command-Line-Interface#change-password) sets any account's password, with no email:

```bash
php cli.php cmd=change-password user=<user name> password='<new password>'
```

## The First Admin Account

The installer makes the first account, with the `admin` role, from the user name, email address and password given to it. See [[Installation|v2-Installation#your-first-property]]. The Users screen shows it with the **Real Name** `default admin`. It is an ordinary `admin` account: its name and role can be changed, and it can be deleted while another account has the `admin` role.

## Emails About an Account

| Email | Sent to | When |
|---|---|---|
| **OWA User Account Setup** | The new user | Their account is added. Their user name and a link to set a password, for 7 days |
| **Your New OWA Password** | The account's address | A reset is requested. A link to set a password, for 24 hours |
| **Password Change Complete** | The account's address | A password is set from either link above |
| **Your account email address was changed** | The previous address | The account's own address is changed on **User Profile** |
| **An application password was made for your account** | The account's address | See [[Application Passwords\|v2-Application-Passwords#making-one]] |

A password changed on **User Profile** or with `change-password` sends no email. Links in these emails are built from `OWA_PUBLIC_URL`. How OWA sends mail is set with the `OWA_MAILER_*` constants; see the mailer rows of [[Settings|v2-Settings#base]].

## Roles and Permissions

| To | Who |
|---|---|
| Use the Users screen: add, edit and delete accounts, revoke another user's application passwords | Administrators |
| Change your own name and password | Every signed-in user |
| Change your own email address | Administrators |

An installation can let other roles do more; see [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

- **Logout** ends every session of the account, on every device. 1.x cleared only the browser's own cookie.
- Invitation and reset links expire, after 7 days and 24 hours. A link sent by 1.x no longer works; request a new one.
