> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Notifications]].

Notifications are shown under the bell in the header of every admin and report screen. They are OWA's release announcements and the notices automatic updates raise, and every signed-in user sees them, whatever their role. A notice about an account's [[application passwords|v2-Application-Passwords]] (one was made, or should be reviewed after a password change) is shown to that account only.

## The bell

The badge counts the notifications you have not read. Opening the bell lists them, newest first, each with its title, a short excerpt, a link to the release and its age. Selecting one marks it read: it stays in the list, no longer counted. Its **Dismiss notification** button removes it from your list.

Read and dismissed are per user: marking or dismissing one changes nothing for anyone else.

## Release announcements

The `core-update` job reads OWA's releases from the update host four times a day, at times each install derives for itself, and stores each release it does not already have. [[Automatic updates|v2-Automatic-Updates]] choose from the same listing. Opening the bell shows what is stored, and does not contact the update host.

To run it now:

```bash
php cli.php cmd=core-update
```

It runs on the `full` server (see [[Server Roles|v2-Server-Roles]]). Running it twice does not store a release twice.

| | |
|---|---|
| The source | `auto_update_releases_url`, config only. Default `https://updates.openwebanalytics.com/releases`, which redirects to GitHub's releases API |
| The first fetch | Stores the newest three releases, not the whole page |
| Later fetches | Store each new release, none older than the newest already stored. Draft releases are skipped |
| A release automatic updates will install | Not announced; the notice that it is installed takes its place. Only releases automatic updates will not install are announced: a major release, a minor one while updates are patches only, or every release while automatic updates are off, on a checkout, or on a server that is not `full` |
| A fetch that fails | Stores nothing, and the next run tries again |
| Links | Kept only when they are `https:` URLs |

Stored notifications are not deleted.

## Automatic update notices

Automatic updates raise a notice when a release cannot be installed, installs, or fails. Each is raised once. Those marked as e-mailed below are sent at once to `admin_notice_email`, or to every admin user's address while that is empty.

| Notice | Severity | E-mailed |
|---|---|---|
| A release cannot be installed yet, and why: the listing, its download, a requirement, the files or temporary directory automatic updates need, once it has lasted 12 hours | warning | yes |
| A release needs to be installed by hand, and the backup to take | warning | yes |
| A release is installed | info | while **E-mail When An Update Installs** is on |
| An install failed, was reverted, and will not be tried again. Raised after its last attempt, or at once for a release that did not start | warning | yes |
| An install is broken: a step after the new release started failed (its schema updates, its tracking bundles, its own release check) | critical | yes |

A failed install's notice says what failed and why, whether the install was reverted or is broken, and what to do. It ends with each step the install took, up to where it stopped. See [[Automatic Updates|v2-Automatic-Updates#failures-and-recovery]].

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

The bell uses three routes of the `base` module's `v1` API. Each answers for the signed-in user and requires `view_site_list`, which every signed-in role holds:

| Method | Route | Does | Answers |
|---|---|---|---|
| `GET` | `notifications` | Every notification the user has not dismissed, newest first: `id`, `read`, `type`, `title`, `excerpt`, `url`, `published_at` | 200 |
| `POST` | `notifications`, with `notificationId` | Marks it read | 202 |
| `DELETE` | `notifications`, with `notificationId` | Dismisses it | 202 |

The list is not paged, and is capped at 1,000 rows. The badge is counted from it. `POST` and `DELETE` need a nonce, which the page supplies, and answer 404 for a notification that does not exist or is addressed to another user. No parameter names a user. See [[REST API|v2-REST-API]].

## Related

- [[Scheduled Jobs|v2-Scheduled-Jobs]]: the scheduler `core-update` runs on
- [[Automatic Updates|v2-Automatic-Updates]]: what the update notices are about
- [[Data Retention|v2-Data-Retention]]: what 2.0 keeps and prunes

## Changes from 1.x

**Announce New Visitors Via E-mail** (`announce_visitors`) is removed. No e-mail is sent when a session starts.
