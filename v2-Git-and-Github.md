> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[OWA Git Github|OWA-Git-Github]].

OWA's code is in the GitHub repository [Open-Web-Analytics/Open-Web-Analytics](https://github.com/Open-Web-Analytics/Open-Web-Analytics), and this wiki is that repository's wiki.

## Branches

| Branch | What it holds |
|---|---|
| `master` | Development of the current release line, and the repository's default branch. Pull requests are opened against it |
| `release-<version>` | The code a release was built from. The release's tag points at it. Not updated afterwards |
| `fix/…`, `feat/…`, `refactor/…`, `chore/…`, `test/…`, `perf/…`, `docs/…`, `ci/…` | One change each, for a pull request |

`vendor/` and the built assets are not in git. After checking out a branch, run `composer install` and `npm ci && npm run build`. See [[Development|v2-Development#setting-up-a-checkout]].

## Pull requests

- One change per pull request, and one step of it per commit.
- A commit message is a short summary line, a blank line, then a paragraph saying what changed and its effect.
- Every change comes with tests, and updates the existing tests it affects. CI runs them on every pull request. See [[Testing|v2-Testing]].
- Do not open a public issue or pull request for a security vulnerability. `SECURITY.md` says how to report one.

`CONTRIBUTING.md` in the repository has the rest.

## Changes from 1.x

1.x maintenance is on the `v1` branch. A fix for a 1.x release is opened against `v1`.
