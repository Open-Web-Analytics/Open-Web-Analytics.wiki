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

The `core-update` job reads OWA's releases from the update host four times a day and stores each new one as a notification. Opening the bell does not contact the update host. To read the releases now:

```bash
php cli.php cmd=core-update
```

| | |
|---|---|
| Runs on | A `full` server; see [[Server Roles\|v2-Server-Roles]] |
| Source | `OWA_AUTO_UPDATE_RELEASES_URL`. The default is `https://updates.openwebanalytics.com/releases` |
| First run | Stores the newest three releases |
| Later runs | Store each release newer than the newest one stored. Drafts are skipped |
| A release automatic updates will install | Not announced. Its **OWA** *version* **is installed** notice takes its place. See [[Automatic Updates\|v2-Automatic-Updates]] |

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

Turning off the `core-update` job in `owa-config.php` stops release announcements and automatic updates:

```php
define( 'OWA_SCHEDULED_JOBS', [
    'core-update' => [ 'schedule' => 'off' ],
] );
```

Notifications already stored stay in each user's bell until they dismiss them. See [[Scheduled Jobs|v2-Scheduled-Jobs]].

## Changes from 1.x

- The bell replaces the OWA News panel on the dashboard.
- **Announce New Visitors Via E-mail** is removed. No e-mail is sent when a session starts.
