> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Development]].

Setting up a checkout of OWA 2.0 to work on, building it, and the style and static analysis checks a change has to pass. The test suites are on [[Testing|v2-Testing]]; branches, pull requests and releases are on [[Git and GitHub|v2-Git-and-Github]].

## What a checkout needs

| | |
|---|---|
| PHP | 8.2 or later, with the extensions on [[Technical Requirements\|v2-Technical-Requirements#php]]. CI runs PHP 8.2 to 8.5 |
| Composer | 2 |
| Node.js and npm | CI and the Release Packager use Node 22 |
| A database server | MySQL 8.0.21 or later, or MariaDB 10.11 or later, to install into |

`vendor/` and the built assets are not in git.

## Setting up a checkout

1. Clone the repository and check out `v2`, where 2.0 is developed:

   ```bash
   git clone https://github.com/Open-Web-Analytics/Open-Web-Analytics.git owa
   cd owa
   git checkout v2
   ```

2. Install the PHP dependencies, development tools included:

   ```bash
   composer install
   ```

3. Install the JavaScript dependencies and build the assets:

   ```bash
   npm install
   npm run build
   ```

4. Install OWA into a database, with the web installer or `php cli.php cmd=install`. See [[Installation|v2-Installation]].

5. Add the scheduler's cron entry. Reports stay empty until it has built a cube. See [[Scheduled Jobs|v2-Scheduled-Jobs]].

A checkout with no `vendor/` still boots far enough for the installer's first page, which reports **Dependencies** `missing` with "Run 'composer install' in the top level OWA directory." One with no build reports **Built assets** `missing` with "Run 'npm run build' in the top level OWA directory."

After pulling or switching branches, run `composer install`, `npm install` and `npm run build` again.

## PHP dependencies

The root `composer.json` requires PHP and `wikimedia/composer-merge-plugin`, which merges each module's `modules/*/composer.json` into it:

| Module | Requires |
|---|---|
| `Base` | `guzzlehttp/guzzle`, `phpmailer/phpmailer`, `symfony/filesystem`, `symfony/yaml`, `ua-parser/uap-php` |
| `MaxmindGeoip` | `maxmind-db/reader` |
| `Sqs` | `aws/aws-sdk-php` |

The development tools are in the root `require-dev`: PHPUnit 10.5, PHPStan 2.1 and PHP-CS-Fixer 3.

- `config.platform.php` is `8.2.0`, so dependencies resolve for PHP 8.2 whichever PHP runs Composer.
- Composer's `pre-autoload-dump` script removes every AWS SDK service but SQS.
- The autoloader maps `OWA\Core\` to `Core/` and `OWA\Module\` to `modules/`. See [[Framework Overview|v2-Framework-Overview#namespaces-and-layout]].

After editing a module's `composer.json`, run `composer update`.

## JavaScript and CSS

| Command | Does |
|---|---|
| `npm run build` | A production build of every package (`webpack-cli --mode production`) |
| `npm start` | A development build that rebuilds on change (`webpack-cli --mode development --watch`) |

Webpack 5 builds all of OWA's JavaScript and CSS. `webpack.config.js` holds no list of bundles: it reads `build.manifest.json` from each module directory, in directory-name order, and makes one webpack configuration per package, named `<Dir>:<package>`. To build one package:

```bash
npx webpack-cli --mode production --config-name Base:owa.tracker.js
```

### build.manifest.json

Paths are relative to the module's directory. `outputDir` may leave it: OWA's packages write into `public/`.

| Key | Package type | |
|---|---|---|
| `name` | both | The output file's name |
| `type` | both | `js` or `css` |
| `outputDir` | both | Where the output is written |
| `entry` | `js` | The entry module |
| `splitVendors` | `js` | `false`, or the chunk name for code imported from `node_modules` |
| `licence` | `js` | A licence file copied beside the output as `<name>.LICENSE.txt` |
| `pluginApi` | `js` | `{ path, export }`: the class whose `registerLazyPlugin()` a lazy plugin's stub calls |
| `bundleManifest` | `js` | A file to write listing the output and each lazy chunk with its SHA-256 |
| `files` | `css` | The stylesheets, in cascade order |
| `copy` | `css` | `{ from, to, ignore }` entries: files the stylesheet's `url()`s name, copied beside the output |

A manifest can also add to another module's package. Domstream's does both:

```json
{
    "contributes": {
        "owa.tracker.js": [ "src/tracker/Overlay.js" ]
    },
    "contributes_lazy": {
        "owa.tracker.js": [
            {
                "name": "domstream",
                "chunk": "owa.domstream",
                "entry": "src/tracker/Recorder.js",
                "methods": [ "trackDomStream", "setDomstreamSampleRate" ],
                "reservedEventNames": [ "domstream" ]
            }
        ]
    }
}
```

- `contributes`: each file joins the package's entry, ahead of the package's own entry.
- `contributes_lazy`: the plugin is built as its own chunk. The build generates a stub, compiled into the package, that registers the plugin's `methods` and loads the chunk the first time one is called.

A contribution to a package no manifest declares fails the build.

### What the build writes

| Path | What |
|---|---|
| `public/base/dist/owa.tracker.js` | The tracker, from `modules/Base/src/tracker/tracker-dom.js`, with Domstream's overlay code contributed |
| `public/base/dist/owa.tracker.js.LICENSE.txt` | The tracker's BSD-3 licence. The rest of OWA is GPL-2.0 |
| `public/base/dist/owa.domstream.js` | Domstream's lazy recorder chunk |
| `public/base/dist/owa.heatmap.js`, `owa.player.js` | The overlay chunks, loaded with `import()` |
| `public/base/dist/owa.reporting-combined-min.js` | The reporting bundle, from `modules/Base/src/reporting/reporting-entry.js`, as one file |
| `public/base/css/owa.reporting-css-combined.css` | Five of the stylesheets in `modules/Base/css/` (`owa.css`, `owa.admin.css`, `owa.report.css`, `owa.grid.css`, `owa.shell.css`), combined and not minified, with the rest of `modules/Base/css/` (fonts, sprites) copied beside it |
| `public/base/i/` | `modules/Base/i/`, copied |
| `public/.htaccess` | Grants access to `public/` on servers that read `Require` but not `<If>` |
| `modules/Base/build/owa.tracker.manifest.json` | The tracker's bundle manifest: each file and its SHA-256 |
| `.build/generated/` | The lazy-plugin stubs |

All of it is git-ignored. The release tarball ships `public/` as the packager built it, and leaves out `modules/Base/src`, `modules/Domstream/src`, `package.json` and the webpack configuration.

`public/tracker/` is not build output. OWA writes each Profile's tracking bundle there when the Profile is created, its tag settings are saved, or its bundle is republished. See [[Tracking Tag|v2-Tracking-Tag]].

### A new tracker build is an update

Base records the hash of `modules/Base/build/owa.tracker.manifest.json` as its `tracker_build` setting. When a build produces a tracker with a different hash, Base reports an update pending, and the admin screens show the update notice until it is applied. Tracking, scheduled jobs and the REST API keep running meanwhile. `php cli.php cmd=core-update-schema` records the new hash and republishes the Profiles' bundles that are stale or missing.

`babel.config.js` is used by Jest only. Webpack does not read it.

## User-facing strings

Text shown to people goes through `\OWA\Core\CoreAPI::t()`, or `tn()` for a count, in PHP, and `OWA.l()` or `OWA.ln()` in the reporting JavaScript. The English text is the key.

The English catalogue, `conf/strings/en.php`, and the keys the reporting JavaScript uses, `conf/strings/script-keys.php`, are generated from those calls:

```bash
php cli.php cmd=strings-extract
```

Run it after adding or rewording a string. `StringsCatalogueTest` fails with "conf/strings/en.php is out of date: run php cli.php cmd=strings-extract" when the files differ from what the code says. A translation is `conf/strings/<locale>.php`, mapping the English to the translated text.

## Coding style

`.php-cs-fixer.dist.php` applies four PHP-CS-Fixer rules and no preset:

| Rule | Effect |
|---|---|
| `indentation_type` | Indentation is four spaces. A tab in leading whitespace becomes four spaces |
| `array_syntax` (`short`) | `[]`, not `array()` |
| `no_closing_tag` | No `?>` at the end of a file that is only PHP |
| `single_blank_line_at_eof` | The file ends in one newline |

Nothing else about the layout is changed, so the blank line after an opening brace stays. Templates are checked too; the rules touch PHP tokens only, not the HTML between them.

It checks every `.php` file except git-ignored paths, `vendor/`, `node_modules/` and the two generated string files. `owa-data/index.php` and `owa-data/logs/index.php` are checked although `owa-data/` is ignored.

```bash
composer cs        # lists what would change, with the diff; exits non-zero if anything would
composer cs:fix    # applies it
```

Both run sequentially, in one process.

## Lint and static analysis

| Command | Does |
|---|---|
| `composer lint` | `php -l` on every `.php` file outside `vendor/` and `node_modules/` |
| `composer phpstan` | PHPStan with `phpstan.neon`, in one process, with a 1 GB memory limit |

PHPStan runs at **level 6** with **no baseline**, over `Core`, `modules` (templates included), `api` and the root entry points (`owa.php`, `owa_env.php`, `log.php`, `index.php`, `cli.php`, `install.php`, `blank.php`). It leaves out `vendor/`, `node_modules/`, `public/`, `tests/` and `owa-config*.php`.

- `$view` in a template is an `OWA\Core\ViewScope`, declared a universal object crate, so `$view->anything` is not reported as an undefined property.
- The `owa-config.php` constants (`OWA_DB_*`, `OWA_PUBLIC_URL`, `OWA_SERVER_ROLE` and the rest) are declared dynamic, so PHPStan does not take a value from one `define()` it finds.
- `tests/phpstan/EntityFactoryReturnType.php` gives `CoreAPI::entityFactory()` the class of the entity it is asked for. Composer's `autoload-dev` loads it.
- Paths in `phpstan.neon` are relative to that file. A copy elsewhere analyses nothing and reports no errors.

CI runs `lint`, `phpstan`, `cs` and the PHPUnit suite on every pull request. See [[Testing|v2-Testing#github-actions]].

## Debugging

`define('OWA_DEBUG', true);` in `owa-config.php` writes debug lines to OWA's error log as well as notices and errors, routes PHP's own errors there, and has the tracker log to the browser console. The log is `logs/errors_<hash>.txt` in the data directory, `owa-data/` unless `OWA_DATA_DIR` names another. Under the CLI each line is also printed. See [[Troubleshooting|v2-Troubleshooting]].

## Reference tables in the wiki

Many tables on the v2 wiki pages are generated from the code by `tests/tools/wiki/generate.php`, between `<!-- BEGIN GENERATED: <section> -->` and `<!-- END GENERATED: <section> -->` markers. A setting's, command's or metric's description is written in the code that declares it.

```bash
php tests/tools/wiki/generate.php --list        # the sections
php tests/tools/wiki/generate.php settings      # print one section
```

`--wiki <dir>` rewrites every marked section of a wiki checkout, and `--check <dir>` exits 1 if it would change anything. The **Publish reference documentation** workflow runs `--wiki` when a release is published. See [[Git and GitHub|v2-Git-and-Github#workflows]].
