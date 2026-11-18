> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Notifications]].

Notifications are OWA's release announcements, shown under the bell in the header of every admin and report screen. Every signed-in user sees them, whatever their role.

## The bell

The badge counts the notifications you have not read. Opening the bell lists them, newest first, each with its title, a short excerpt, a link to the release and its age. Selecting one marks it read: it stays in the list, no longer counted. Its **Dismiss notification** button removes it from your list.

Read and dismissed are per user. Marking or dismissing one changes nothing for anyone else.

## Where they come from

The `fetch-notifications` job reads OWA's GitHub releases once a day, at a time each install derives for itself, and stores each release it does not already have. The bell reads only the database, so a slow or unreachable GitHub delays the news and not the page.

```bash
php cli.php cmd=fetch-notifications
```

runs it now. It takes no arguments and runs on the `full` and `worker` [[server roles|v2-Server-Roles]]. Running it twice stores nothing twice.

| | |
|---|---|
| The source | `owa_news_url`, config only. Default `https://api.github.com/repositories/3891123/releases?page=1&per_page=5` |
| The first fetch | Stores the newest three releases, not the whole page |
| Later fetches | Store each new release, none older than the newest already stored. Draft releases are skipped |
| A fetch that fails | Logs **Could not reach** *url* **; leaving notifications unchanged.** and stores nothing. The job is not counted as failed, and the next day's run tries again |
| A response that is not a list of releases | Such as GitHub's rate-limit answer. Logs **Unexpected response from** *url* **; nothing stored.** |
| Links | Kept only when they are `https:` URLs |

Stored notifications are not deleted.

## Turning it off

`fetch-notifications` is an ordinary scheduled job. Turn it off in `owa-config.php`:

```php
define( 'OWA_SCHEDULED_JOBS', array(
    'fetch-notifications' => array( 'schedule' => 'off' ),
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

- [[Scheduled Jobs|v2-Scheduled-Jobs]]: the scheduler `fetch-notifications` runs on
- [[Data Retention|v2-Data-Retention]]: what 2.0 keeps and prunes
