> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Notifications]].

Notifications are OWA's release announcements, and the notices automatic updates raise for the administrators, shown under the bell in the header of every admin and report screen. Every signed-in user sees them, whatever their role.

## The bell

The badge counts the notifications you have not read. Opening the bell lists them, newest first, each with its title, a short excerpt, a link to the release and its age. Selecting one marks it read: it stays in the list, no longer counted. Its **Dismiss notification** button removes it from your list.

Read and dismissed are per user. Marking or dismissing one changes nothing for anyone else.

## Release announcements

The `core-update-check` job reads OWA's GitHub releases every six hours, at a time each install derives for itself, and stores each release it does not already have. The bell reads only the database, so a slow or unreachable GitHub delays the news and not the page. The same listing is what [[automatic updates|v2-Automatic-Updates]] choose from.

```bash
php cli.php cmd=core-update-check
```

runs it now. It runs on the `full` and `worker` [[server roles|v2-Server-Roles]]. Running it twice stores nothing twice.

| | |
|---|---|
| The source | `auto_update_releases_url`, config only. Default `https://api.github.com/repos/Open-Web-Analytics/Open-Web-Analytics/releases?per_page=100` |
| The first fetch | Stores the newest three releases, not the whole page |
| Later fetches | Store each new release, none older than the newest already stored. Draft releases are skipped |
| A fetch that fails | Stores nothing, and the next run tries again |
| Links | Kept only when they are `https:` URLs |

Stored notifications are not deleted.

## Automatic update notices

Automatic updates raise a notice when a release is staged, cannot be installed, or installs or fails. Each is raised once, and e-mailed at once to `admin_notice_email`, or to every admin user's address while that is empty.

| Notice | Severity | E-mailed |
|---|---|---|
| A release will be installed, and when | info | yes |
| A release cannot be installed automatically yet, and why | warning | yes |
| A release needs to be installed by hand, and the backup to take | warning | yes |
| A release could not be downloaded | info | no |
| It has not downloaded for a week | warning | yes |
| A release is installed | info | while **E-mail When An Update Installs** is on |
| An install failed | warning | yes |
| An install keeps failing, now retried weekly, and a reminder at each weekly attempt | critical | yes |
| The new release cannot check for its own updates | critical | yes |

The e-mail goes from the CLI run that raises the notice, never from a page request, and is not retried. See [[Automatic Updates|v2-Automatic-Updates]].

## Turning it off

`core-update-check` is an ordinary scheduled job. Turning it off stops both the release announcements and automatic updates:

```php
define( 'OWA_SCHEDULED_JOBS', array(
    'core-update-check' => array( 'schedule' => 'off' ),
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

- [[Scheduled Jobs|v2-Scheduled-Jobs]]: the scheduler `core-update-check` runs on
- [[Automatic Updates|v2-Automatic-Updates]]: what the update notices are about
- [[Data Retention|v2-Data-Retention]]: what 2.0 keeps and prunes
