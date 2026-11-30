> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Notifications]].

The bell in the header of every admin and report screen holds your notifications: new OWA releases, notices from automatic updates, and notices about your account's application passwords.

## The Bell

Select the bell to open the list, newest first.

![The bell open, with a release announcement, an update notice and a read application password notice](images/v2/notifications/bell.png)

| Control | What it does |
|---|---|
| Badge on the bell | The number of notifications you have not read. Hidden when there are none |
| A notification | Its title, a short excerpt and how long ago it arrived. Selecting it marks it read: it stays in the list and is no longer counted. A title that is a link opens in a new tab |
| **×** | Dismisses the notification: it leaves your list |

A warning or a critical notice has a coloured icon. Reading and dismissing change your own list only.

## What You Are Notified About

| Notification | Who sees it |
|---|---|
| A new OWA release. See [Release announcements](#release-announcements) | Every signed-in user |
| A notice from automatic updates. See [Automatic update notices](#automatic-update-notices) | Every signed-in user |
| **An application password,** *name***, was made for your account.** Raised when the email about it could not be sent | The account |
| **Your password was changed. Review your** *n* **application passwords.** Links to your [[application passwords\|v2-Application-Passwords]] | The account, after a password change, when it has any |

## Release Announcements

OWA reads its releases from the update host four times a day and adds each new one to the bell. How the releases are read is on [[Automatic Updates|v2-Automatic-Updates#1-the-listing]].

## Automatic Update Notices

Automatic updates raise each of these once. The e-mailed ones are also sent to **Admin Notice E-mail Address**, or to every admin account's address while it is empty.

| Notice | Icon | E-mailed |
|---|---|---|
| A release cannot be installed yet, and why, once the problem has lasted 12 hours | warning | Yes |
| A release must be installed by hand, and the backup to take | warning | Yes |
| **OWA** *version* **is installed** | — | When **E-mail When An Update Installs** is on |
| An install failed, was reverted, and will not be tried again | warning | Yes |
| An install is broken: a step after the new release started failed | critical | Yes |

A failed or broken install's notice says what failed, what to do, and each step the install took. See [[Automatic Updates|v2-Automatic-Updates#failures-and-recovery]].

## Turning Them Off

An operator who turns off the `core-update` job also turns off release announcements and automatic update notices; see [[Automatic Updates|v2-Automatic-Updates#1-the-listing]]. Notifications already in your bell stay until you dismiss them.

## Roles and Permissions

| To | Who |
|---|---|
| Open the bell, and read and dismiss your notifications | Every signed-in user |

The roles are on [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

- The bell replaces the OWA News panel on the dashboard.
- **Announce New Visitors Via E-mail** is removed. No e-mail is sent when a session starts.
