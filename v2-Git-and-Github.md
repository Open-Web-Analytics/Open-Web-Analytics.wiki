> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[OWA Git Github|OWA-Git-Github]].

OWA's code is in the GitHub repository [Open-Web-Analytics/Open-Web-Analytics](https://github.com/Open-Web-Analytics/Open-Web-Analytics), and this wiki is that repository's wiki.

## Branches

| Branch | What it holds |
|---|---|
| `v2` | 2.0 development. New work is based on it, and pull requests are opened against it |
| `master` | The 1.x line, the repository's default branch. It takes fixes only |
| `release-<version>` | Made by the Release Packager for each release: the code the release was built from, plus one commit stamping the version. The release's tag points at that commit. Not updated afterwards |
| `hotfix-<version>` | A 1.x patch release: cut from an earlier release's base, with the fixes cherry-picked onto it, and packaged from there |
| `fix/…`, `feat/…`, `feature/…`, `refactor/…`, `chore/…`, `test/…`, `perf/…`, `docs/…`, `ci/…` | One change each, for a pull request |

`vendor/` and the built assets are not in git. After checking out any branch, run `composer install` and `npm install && npm run build`. See [[Development|v2-Development#setting-up-a-checkout]].

## When 2.0 is released

This is the plan, not yet the state of the repository:

| Branch | After 2.0 |
|---|---|
| `master` | `v2` is merged into it, and 2.0 is cut from it. 2.x development continues on it |
| `v1` | New. Carries 1.x maintenance; 1.x patch releases are cut from it |
| `v2` | Merged into `master` |

## Pull requests

- One change per pull request, and one step of it per commit.
- A commit message is a short summary line, a blank line, then a paragraph saying what changed and its effect.
- Every change comes with tests, and updates the existing tests it affects. See [[Testing|v2-Testing]].
- Do not open a public issue or pull request for a security vulnerability. `SECURITY.md` says how to report one.

`CONTRIBUTING.md` in the repository has the rest.

## Workflows

| Workflow | File | Runs |
|---|---|---|
| **CI** | `.github/workflows/ci.yml` | On every pull request, and every push to `master`, `v2` and `v1`. Lint, PHPStan, coding style, PHPUnit, Jest, the isolation sweep, the upgrade cycle, the automatic update test and the end-to-end suites. See [[Testing\|v2-Testing#github-actions]] |
| **Release Packager** | `.github/workflows/main.yml` | By hand. Builds a release and opens a draft GitHub release |
| **Publish reference documentation** | `.github/workflows/publish-docs.yml` | When a release is published, or by hand with a tag. Regenerates the wiki's generated sections from that tag |

### Release Packager

Run from the Actions tab, or with `gh`, on the branch to release from and with the version:

```bash
gh workflow run "Release Packager" --ref <branch> -f version=2.0.0
```

It runs three jobs:

| Job | Does | Can |
|---|---|---|
| `branch` | Refuses a version that is not three numbers. Checks out the branch it was run on, creates `release-<version>` from it, sets `const VERSION = '<version>';` in `Core/Env.php` and `"version"` in `package.json`, commits "Updating version string." and pushes the branch | Push |
| `build` | Checks out that commit, runs `composer install --no-dev --optimize-autoloader` on PHP 8.2, `npm ci` and `npm run build` on Node 22, and packs the checkout into `owa_<version>_packaged.tar` | Read the repository only. No secrets |
| `sign` | Waits for a maintainer's approval (the `release-signing` environment, which holds the signing key). Checks out the same commit and checks the tarball against it with `.github/scripts/release-verify.sh`: every file of the commit there unchanged, nothing else outside `vendor/`, `public/`, `modules/Base/build/` and `release.php`, no links, no name twice. Signs the tarball with `.github/scripts/release-sign.php`, checks the signature against the keys that commit trusts, and opens a **draft** release, tagged `<version>` on `release-<version>`, with the tarball and `owa_<version>_packaged.tar.sig` attached | Use the signing key, and create the release. Runs no dependency: only GitHub's checkout and artifact actions, the runner's PHP and `gh` |

npm's and composer's install scripts, and the setup actions, run only in `build`, so none of them can reach the key, or change OWA's own files in the tarball. They can still change `vendor/`, `public/` and `release.php`, which the check does not read. Every action is pinned to a commit. `tests/ReleasePackagerWorkflowTest.php` checks both, and that no `${{ }}` expression is pasted into a shell script.

Publish the draft by hand. A draft has no tag until it is published.

A run uses the workflow file of the branch it runs on. These steps are the 2.0 branch's; 1.x branches stamp `OWA_VERSION` in `owa_env.php` instead. Until the packager stamps it, `Core/Env.php` reads `const VERSION = 'master';`.

The tarball leaves out:

| Left out | |
|---|---|
| Development and build files | `composer.json`, `composer.lock`, `package.json`, `package-lock.json`, `webpack.config.js`, `webpack.public-htaccess.js`, `babel.config.js`, `jest.config.js`, `phpunit.xml`, `phpstan.neon`, `.php-cs-fixer.dist.php`, `playwright*.config.js` |
| Source compiled into `public/` | `modules/Base/src`, `modules/Domstream/src` |
| Tests and their output | `tests/`, `.phpunit.cache`, `.php-cs-fixer.cache`, `test-results`, `playwright-report` |
| Git and tooling | `.git`, `.github`, `.gitignore`, `.gitattributes`, `.gitconfig`, `node_modules`, `.build` |

It includes `vendor/` with production dependencies only, and the built `public/`.

### Publish reference documentation

On a published release, the workflow checks out the release's tag, runs `composer install --no-dev`, clones the wiki, runs `php tests/tools/wiki/generate.php --wiki` on it, and commits and pushes if anything changed. Only the text between a page's `<!-- BEGIN GENERATED: <section> -->` and `<!-- END GENERATED: <section> -->` markers is replaced. A marker naming a section that does not exist fails the run. See [[Development|v2-Development#reference-tables-in-the-wiki]].
