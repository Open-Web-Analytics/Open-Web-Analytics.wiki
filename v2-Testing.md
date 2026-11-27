> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Testing]].

OWA's test suites, how to run each one, and what CI runs. Setting up a checkout, and the lint, style and static analysis commands, are on [[Development|v2-Development]].

| Suite | Tool | Covers | Needs |
|---|---|---|---|
| PHP | PHPUnit 10.5 | Core and module classes, ingestion, cube builds, REST and CLI controllers, schema updates, templates | A database, for the tests that use one. They skip without one |
| JavaScript | Jest 30, jsdom | The tracker, and the reporting bundle and its widgets | The built reporting bundle, for the tests in `tests/js/reporting/` |
| End to end | Playwright, Chromium | The installer, the reports, the admin screens, the tracker in a browser | A database server and the built assets |
| Upgrade cycle | `tests/tools/upgrade_cycle.php` | Every schema update, down and up again, against a database with a history | A scratch database |

Everything under `tests/` is left out of the release tarball.

## PHPUnit

`phpunit.xml` runs every `*Test.php` in `tests/`, with `tests/bootstrap.php`. A PHP warning or deprecation fails the run (`failOnWarning`).

```bash
composer test                                  # the whole suite
vendor/bin/phpunit tests/SettingsRegistryTest.php   # one file
vendor/bin/phpunit --filter testName           # by test name
```

### With and without a database

A test that needs the database requires `tests/bootstrap_owa.php`, which boots OWA in the `tracking` request type, as `log.php` does, against the database `owa-config.php` names. When no database answers, `owa_test_db_available()` returns false and those tests skip. Without `owa-config.php`, `tests/bootstrap.php` defines `OWA_DB_TYPE` and `OWA_AUTH_KEY` so the classes still load.

With a database:

- the tests write to it, and each removes what it wrote;
- for as long as the PHPUnit process runs, it holds the lease of every scheduled job, so `schedule-run` on the same install skips each job ("already running") instead of building cubes under the tests. A job already running when the suite starts is waited for, up to two minutes;
- tracking bundles a test publishes go to a temporary directory, not the install's `public/tracker/`.

Base classes for tests: `IngestionTestCase`, `RestControllerTestCase` and `CliControllerTestCase` in `tests/`.

### Running it the ways CI does

A suite that passes on a development install can fail in CI, which runs it once with no database and once a file at a time on a fresh one. Four scripts reproduce those runs:

| Command | Does |
|---|---|
| `composer test:configless [file]` | Copies the working tree, `vendor/` included, to a temporary directory without `owa-config.php` or `owa-data/`, and runs PHPUnit there: the CI unit job's conditions. Uncommitted changes are included |
| `composer test:isolation [files…]` | Runs each test file in its own PHPUnit process and lists the files that pass in the suite but fail alone, which depend on something an earlier test did |
| `composer test:scratch [--via cli\|web] [phpunit args]` | Stashes `owa-config.php`, installs into scratch databases (with `cmd=install`, or through the web installer with Playwright), runs PHPUnit against that install, and restores the config on any exit |
| `composer test:upgrade [--verbose]` | The upgrade cycle, below |

`test:scratch` and `test:upgrade` take the install's `owa-config.php` away while they run, so the install they run on is down until they finish. If one is killed, recover with `php tests/e2e/install_harness.php doctor` (`test:scratch`) or `php tests/e2e/selfhost_harness.php doctor` (`test:upgrade`).

## The upgrade cycle

Every other test environment is a fresh install: `Module::install()` builds the tables from the current entities and records the latest schema version, so no update runs. `composer test:upgrade` (`tests/tools/upgrade_cycle_run.sh`) makes a database with a history and runs the updates against it:

1. `selfhost_harness.php up` installs into a scratch database.
2. `upgrade_cycle.php down` fingerprints the schema, then rolls the updates back one at a time, as far as their `down()`s go.
3. `php cli.php cmd=core-update-schema` brings it forward again.
4. `upgrade_cycle.php verify` checks the schema matches the first fingerprint, then re-applies every rolled-back update to the schema it already built, each of which has to succeed.

`upgrade_cycle.php` refuses a database whose name does not contain `scratch`, `owa_test`, `selfhost` or `tmp`. See [[Schema Updater|v2-Schema-Updater]].

## Jest

`jest.config.js` runs `tests/js/**/*.test.js` in jsdom, transformed by Babel (`babel.config.js`).

```bash
npm test                          # all of them
npx jest tests/js/Tracker.test.js # one file
```

The tests in `tests/js/reporting/` load the built reporting bundle, `public/base/dist/owa.reporting-combined-min.js`. When it is missing they run `npm run build` themselves, and when that fails they pass without checking it. Build first: `npm run build && npm test`.

## Playwright

The specs are `tests/e2e/*.spec.js`. They use relative URLs against Playwright's `baseURL`, so the same specs run against any installed OWA.

**Every configuration runs one worker** (`workers: 1`, `fullyParallel: false`): the specs share one database and one set of fixtures. Retries are off.

| Command | Configuration | Runs against |
|---|---|---|
| `npm run test:e2e:selfhost` | `playwright.selfhost.config.js` | A scratch install it creates, served by `php -S`. The one to use locally, and what CI runs |
| `npm run test:e2e:install` | `playwright.install.config.js` | The web installer and `cmd=install`, each into scratch databases |
| `npm run test:e2e` | `playwright.config.js` | An install that is already running, at `OWA_E2E_BASE_URL` |

`playwright.install-nostash.config.js` is the install configuration without its setup and teardown, for `test:scratch --via web`. It is not run directly.

First time:

```bash
npm install
npm run build
npx playwright install chromium
```

Every configuration adds ` Open Web Analytics` to Chromium's user agent, and keeps a failed test's trace and screenshot. In CI it also writes an HTML report.

### The self-hosted runner

`npm run test:e2e:selfhost`:

1. Playwright starts `php -S 127.0.0.1:8964` at the checkout's root, through `tests/e2e/selfhost_router.php`, which answers nothing of OWA until step 3 has written the scratch config.
2. Setup refuses to start when the build is missing (`public/base/dist/owa.reporting-combined-min.js`, `public/base/dist/owa.tracker.js`, `public/base/css/owa.reporting-css-combined.css`, `modules/Base/build/owa.tracker.manifest.json`), with "The built assets are missing: … Run `npm run build` in this checkout first."
3. `selfhost_harness.php up` renames any `owa-config.php` to `owa-config.php.e2e-selfhost-bak`, creates the database `owa_e2e_selfhost`, writes a config for it and the `php -S` URL, and runs `php cli.php cmd=install`. The file queue and error log go to `owa-data/e2e-selfhost-logs/`.
4. `seed_reporting_fixtures.php seed` adds the fixtures.
5. The specs run. Some run only under this runner: they check for `OWA_E2E_SELFHOST=1`, which this configuration sets.
6. Teardown removes the fixtures, drops the database and puts the config back, whether the specs passed or not.

It skips `install-*.spec.js` and every spec tagged `@server-config`.

| Variable | Default | |
|---|---|---|
| `OWA_E2E_HOST`, `OWA_E2E_PORT` | `127.0.0.1`, `8964` | Where `php -S` listens |
| `OWA_E2E_DB_HOST`, `_PORT`, `_USER`, `_PASSWORD`, `_TYPE` | Read from the stashed `owa-config.php` | The database server for the scratch database. CI sets them |
| `OWA_E2E_DB_NAME` | `owa_e2e_selfhost` | The scratch database. A name equal to the stashed config's database is refused |

After an interrupted run: `npm run test:e2e:selfhost:doctor`.

### The installer runner

`npm run test:e2e:install` runs three projects in order: `install-web` (the web installer), `install-web-create` (the web installer creating its own database) and `install-cli` (`cmd=install`). Setup stashes `owa-config.php` and creates `owa_e2e_install_scratch` and `owa_e2e_installcli_scratch`; teardown drops them and restores the config. With `OWA_E2E_DB_HOST` set it serves the checkout with `php -S` on port 8965; without it, it drives the installer at `OWA_E2E_BASE_URL`. The timeout is 120 seconds a test, against 60 elsewhere.

After an interrupted run: `npm run test:e2e:install:doctor`.

### The live-server runner

`npm run test:e2e` runs against an install that is already up. Set `OWA_E2E_BASE_URL` to its `index.php`. Setup seeds the fixtures into that install's database and teardown removes them.

It is the only runner that runs `access-hardening.spec.js`, tagged `@server-config`, which checks what the web server allows and denies under OWA's `.htaccess`. `php -S` ignores `.htaccess`, so the other runners skip it.

### Fixtures

`tests/e2e/seed_reporting_fixtures.php` creates a Profile for `https://owa-e2e.example.test` (id `OWA-e2e-reporting-fixture`), users with known passwords for the roles the specs sign in as, 11 page views over four days, and the transactions, clicks, notifications, goal and saved reports the specs check.

| Command | |
|---|---|
| `npm run test:e2e:seed` | `seed_reporting_fixtures.php seed` |
| `npm run test:e2e:teardown` | `seed_reporting_fixtures.php teardown` |
| `php tests/e2e/seed_reporting_fixtures.php info` | The identifiers, as JSON |

The self-hosted and live-server runners seed in their setup; seed by hand only to look at the fixtures. Seeding tops the page views up to 11 and never rewrites them. After changing how a stored value is derived, run `teardown` before `seed`: `"pageviews_seeded": 0` in its output means nothing new was written.

### Writing a spec

Find an element by its role or label first (`getByRole`, `getByLabel`), then by its `data-ui="part:name"` attribute with the `ui()` helper in `tests/e2e/fixtures.js`, such as `ui(page, 'kpi:visits')`. Never by a styling class or id.

## GitHub Actions

`.github/workflows/ci.yml` runs on every pull request and on every push to `master`, `v2` and `v1`. A new push to a branch cancels that branch's run in progress, except on `master` and `v1`.

| Job | Matrix | Runs |
|---|---|---|
| `test`: Lint, analyse & test | PHP 8.2, 8.3, 8.4, 8.5 | `composer install`, `composer lint`, `composer phpstan`, `composer cs` (PHP 8.2 only), `composer test`. No database, so the database tests skip |
| `js`: Tracker JS tests | Node 22 | `npm ci`, `npm run build`, `npm test` |
| `isolation`: Test isolation sweep | MySQL 8.0 with PDO, MySQL 8.0 with mysqli, MariaDB 10.11, MySQL 8.4 on PHP 8.4, MariaDB 11.8 | `selfhost_harness.php up`, then `composer test:isolation`: every test file alone, against a fresh install. Where the database tests run in CI |
| `upgrade`: Schema upgrade cycle | MySQL 8.0, MariaDB 10.11, MySQL 8.4 on PHP 8.4, MariaDB 11.8 | `composer test:upgrade` |
| `core-update`: Automatic updates, end to end | MySQL 8.0, PHP 8.2 | `php tests/tools/self_update_e2e.php`, then the same from the newest 2.x release tag (skipped until there is one) |
| `e2e`: E2E (self-hosted) | MySQL 8.0, MariaDB 10.11, MySQL 8.4 on PHP 8.4, MariaDB 11.8 | `npm run build`, `npx playwright install chromium`, `npm run test:e2e:install`, then `npm run test:e2e:selfhost`. A failure uploads `playwright-report` for 7 days |

The database jobs run the server image as a service, with an empty root password except in `core-update`, and pass its details to the harnesses in `OWA_E2E_DB_*`. The `isolation` and `upgrade` jobs write their verdict to the run's summary page.
