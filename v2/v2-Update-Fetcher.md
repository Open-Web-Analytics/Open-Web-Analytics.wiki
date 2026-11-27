> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

An OWA installation makes these requests to `updates.openwebanalytics.com`, OWA's update host, for its automatic updates. Only the `full` server makes them (see [[Server Roles|v2-Server-Roles]]).

## Every request

| | |
|---|---|
| Method | `GET`, over HTTPS |
| `User-Agent` | `OpenWebAnalytics/<installed version> (+https://updates.openwebanalytics.com/updater)` |
| `Accept` | `application/vnd.github+json, application/octet-stream;q=0.9, */*;q=0.1` |
| Other headers | `Host` only. No body, no cookies |
| Redirects | Followed, up to 5, HTTPS only, with the same headers. The update host redirects every request to GitHub |

## The requests

| Request | Path | When |
|---|---|---|
| The releases listing | `/releases?from=<installed version>` | Four times a day, six hours apart, by the hourly `core-update` job. The hours, and a wait of 0 to 59 seconds before each request, are fixed per installation. Also once for each `php cli.php cmd=core-update` or **Check now**, and once after an update installs. A failed listing can be requested again within the hour by the scheduler's retries of the job |
| A release's tarball | `/download/<version>/owa_<version>_packaged.tar` | After a listing that names a newer release to install, once, and again if GitHub's digest for it changes. The installed release's tarball, once. `cmd=core-install --version=<version>` fetches the one it names |
| Its signature | `/download/<version>/owa_<version>_packaged.tar.sig` | After each tarball |
| `SHA256SUMS` | `/download/<version>/SHA256SUMS` | Before a tarball the listing gives no SHA-256 for |

`from=` is the only parameter. Nothing else about the installation is sent: no site URL, no installation id. Tarballs are downloaded only while automatic updates are on, on a release version of OWA that is not a version control checkout, or by `cmd=core-install`.

## Turning the requests off

| To stop | Set |
|---|---|
| Downloads | **Install Updates Automatically** off (`auto_update`, `OWA_AUTO_UPDATE`). The listing is still requested four times a day, for the notifications bell |
| Every request | The `core-update` job's schedule to `off`: `define( 'OWA_SCHEDULED_JOBS', array( 'core-update' => array( 'schedule' => 'off' ) ) );` in `owa-config.php` (see [[Scheduled Jobs\|v2-Scheduled-Jobs]]). `cmd=core-update`, **Check now** and `cmd=core-install` still request when run |
| Requests to this host | `OWA_AUTO_UPDATE_RELEASES_URL` and `OWA_AUTO_UPDATE_DOWNLOAD_URL`, set to another listing and download location |

See [[Automatic Updates|v2-Automatic-Updates]].
