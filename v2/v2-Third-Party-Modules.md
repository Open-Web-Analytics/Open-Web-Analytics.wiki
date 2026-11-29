> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Third Party Modules or Integrations|Third-Party-Modules-or-Integrations]].

A module adds to OWA without changing OWA's own files. OWA ships five: `Base`, `CurrencyConversion`, `Domstream`, `MaxmindGeoip` and `Sqs`. How to write one is on [[Writing a Module|v2-Writing-a-Module]]. Plugins that put OWA's tracking into other software, such as WordPress, are on [[Integration Plugins|v2-Integration-Plugins]].

## Adding a module to an install

1. Put the module's directory in `modules/`. Its name is PascalCase, such as `modules/Hello/`, and it holds an `OWA\Module\<Dir>\Module` class in `Module.php`.
2. Activate it on **Settings → Server configuration → Modules**, or with `php cli.php cmd=activate module=<name>`. Activating creates its tables.

A directory without that class is not loaded, and the error log names it.

| A module that has | Needs |
|---|---|
| Composer dependencies, in its own `composer.json` | `composer install` (or `composer update`) in OWA's directory, which merges every `modules/*/composer.json` into the root one. The release tarball has no root `composer.json`, so this needs a source checkout |
| JavaScript or CSS, in a `build.manifest.json` | `npm run build`, which writes into `public/`. A browser can load a file from `public/` and not from `modules/`. The tarball has no webpack configuration, so this needs a source checkout too. See [[Development\|v2-Development#javascript-and-css]] |
| Code for the tracker | A `contributes` or `contributes_lazy` entry for `owa.tracker.js` in its `build.manifest.json`, as Domstream has |

## Published modules

None are listed. If you maintain a module for 2.0, open an issue and it can be listed here.

## Changes from 1.x

- A 1.x module does not load on 2.0 until it is ported. 2.0 removed the lowercase module directory with a `module.php`, the `owa_*` class names, and the 1.x module hooks. See [[Changes from 1.x|v2-Changes-from-1.x#removed-in-20]] and `UPGRADING.md` in the repository.
- Community modules published for 1.x (a visitor map, Joomla and Mantis integrations) are no longer available.
