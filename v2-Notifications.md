> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Notifications]].

Notifications are OWA's release announcements, and the notices automatic updates raise for the administrators, shown under the bell in the header of every admin and report screen. Every signed-in user sees them, whatever their role. A notice about an account's [[application passwords|v2-Application-Passwords]], one made for it or a review after a password change, is shown to that account only.

## The bell

The badge counts the notifications you have not read. Opening the bell lists them, newest first, each with its title, a short excerpt, a link to the release and its age. Selecting one marks it read: it stays in the list, no longer counted. Its **Dismiss notification** button removes it from your list.

Read and dismissed are per user. Marking or dismissing one changes nothing for anyone else.

## Release announcements

The `core-update` job reads OWA's releases, through the update host, four times a day at times each install derives for itself, and stores each release it does not already have. The bell reads only the database, so a slow or unreachable update host delays the news and not the page. The same listing is what [[automatic updates|v2-Automatic-Updates]] choose from.

```bash
php cli.php cmd=core-update
```

runs it now. It runs on the `full` and `worker` [[server roles|v2-Server-Roles]]. Running it twice stores nothing twice.

| | |
|---|---|
| The source | `auto_update_releases_url`, config only. Default `https://updates.openwebanalytics.com/releases`, which redirects to GitHub's releases API |
| The first fetch | Stores the newest three releases, not the whole page |
| Later fetches | Store each new release, none older than the newest already stored. Draft releases are skipped |
| A release automatic updates will install | Not announced: the notice that it is installed says so. Announced are the releases it will not install, such as a major, a minor while updates are patches only, or all of them while automatic updates are off, on a checkout or on a server that is not `full` |
| A fetch that fails | Stores nothing, and the next run tries again |
| Links | Kept only when they are `https:` URLs |

Stored notifications are not deleted.

## Automatic update notices

Automatic updates raise a notice when a release cannot be installed, or installs or fails. Each is raised once. Those the table below marks as e-mailed go at once to `admin_notice_email`, or to every admin user's address while that is empty.

| Notice | Severity | E-mailed |
|---|---|---|
| A release cannot be installed yet, and why: the listing, its download, a requirement, the files or temporary directory automatic updates need, once it has lasted 12 hours | warning | yes |
| A release needs to be installed by hand, and the backup to take | warning | yes |
| A release is installed | info | while **E-mail When An Update Installs** is on |
| An install failed and was reverted, and is not tried again: after its last attempt, or at once for a release that did not start. Not while it is still tried again | warning | yes |
| An install is broken: a step after the new release started failed (its schema updates, its tracking bundles, its own release check) | critical | yes |

A failed install's notice says what failed and why, whether the install was reverted or is broken and what to do, and ends with what the install did, step by step, up to where it stopped. See [[Automatic Updates|v2-Automatic-Updates#failures-and-recovery]].

The e-mail goes from the CLI run that raises the notice, never from a page request, and is not retried.

## Turning it off

`core-update` is an ordinary scheduled job. Turning it off stops both the release announcements and automatic updates:

```php
define( 'OWA_SCHEDULED_JOBS', array(
    'core-update' => array( 'schedule' => 'off' ),
) );
```

Notifications already stored stay in the bell until each user dismisses them. See [[Scheduled Jobs|v2-Scheduled-Jobs]].

## REST routes

The bell uses three routes of the `base` module's `v1` API, each answering for the signed-in user and requiring `view_site_list`, which every signed-in role holds:

| Method | Route | Does | Answers |
|---|---|---|---|
| `GET` | `notifications` | Every notification the user has not dismissed, newest first: `id`, `read`, `type`, `title`, `excerpt`, `url`, `published_at` | 200 |
| `POST` | `notifications`, with `notificationId` | Marks it read | 202 |
| `DELETE` | `notifications`, with `notificationId` | Dismisses it | 202 |

The list is not paged: the badge is counted from it. It is capped at 1,000 rows. `POST` and `DELETE` need a nonce, which the page supplies. There is no parameter naming a user. See [[REST API|v2-REST-API]].

## Related

- [[Scheduled Jobs|v2-Scheduled-Jobs]]: the scheduler `core-update` runs on
- [[Automatic Updates|v2-Automatic-Updates]]: what the update notices are about
- [[Data Retention|v2-Data-Retention]]: what 2.0 keeps and prunes
