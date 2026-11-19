> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Settings API|Settings-API]].

How code reads, writes and declares settings. Every setting OWA ships, with its default, scopes and constant, is on [[Settings|v2-Settings]].

A setting belongs to a module and has a name: `base.excluded_ips` is Base's `excluded_ips`. It has a value for the install, and some settings can also hold a value for a Property or a Profile, which overrides the install's. See [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]].

## Reading

```php
\OWA\Core\CoreAPI::getSetting( $module, $name, $scopeType = '', $scopeId = '', $inherit = true );
```

With no scope it answers the install's value:

```php
$ips = \OWA\Core\CoreAPI::getSetting( 'base', 'excluded_ips' );
```

A setting nothing declared and nothing set answers `false`.

### For a Profile or Property

`$scopeType` is `profile`, `property` or `organization`, and `$scopeId` that object's id: a Profile's site id, or a Property's id.

```php
// The value in force for this Profile, wherever it is set.
$ips = \OWA\Core\CoreAPI::getSetting( 'base', 'excluded_ips', 'profile', $siteId );
```

It walks **Profile → Property → Organization → install** and answers the first level that holds a value, then the declared default. A Profile with no Property, or a Property with no Organization, skips the missing level. No setting OWA ships is declared for the `organization` scope, so none holds a value there.

On a server whose role has no database (a `collector`), every scoped read answers the install's value.

`getSiteSetting( $siteId, $name )` is the Profile read of a Base setting. For a site id that names no Profile it answers nothing, not the install's value.

### Whether a level holds its own value

```php
$own = \OWA\Core\CoreAPI::getSetting( 'base', 'excluded_ips', 'profile', $siteId, false );
```

With `$inherit = false` it reads that one level and answers `null` when the level holds no value. A settings screen uses it to show whether a field is overridden here or inherited.

### Every setting of a module

```php
$values = \OWA\Core\CoreAPI::getEffectiveSettings( 'profile', $siteId, 'base' );
```

The module's install values with each level's own values laid over them, nearest level last, as `name => value`.

## Writing

### Install-wide

```php
\OWA\Core\CoreAPI::persistSetting( 'base', 'excluded_ips', '192.0.2.10' );
```

It sets the value for the rest of the request and stores it when the request ends. To store it now, call `\OWA\Core\CoreAPI::configSingleton()->save()`.

`CoreAPI::persistSetting()` returns `true` when the value is now the setting's, and `false` when it refuses, which it does, with a notice in the error log, when:

| Refused when | Notice |
|---|---|
| A constant in `owa-config.php` sets it | `Refusing to persist base.timezone: it is set by OWA_TIMEZONE in owa-config.php, which wins on every boot.` |
| No module declares it | `Refusing to persist <module>.<name>: no module declares it.` |
| It is not declared `storable` | `Refusing to persist <module>.<name>: it is not declared storable, so nothing would ever read the value.` |
| `install` is not among its scopes | `Refusing to persist <module>.<name>: it is declared for <scopes> scope.` |
| The value breaks the declaration's rule | `Refusing to persist <module>.<name>: ` followed by the problem, such as `Visitor Cookie Lifetime (days) is a whole number from 0 to 400.` |

A value equal to the declared default is not stored, and a stored copy is removed, so the install keeps following the default if it changes.

### At a Profile or Property

```php
\OWA\Core\CoreAPI::setScopedSetting( 'profile', $siteId, 'base', 'anonymize_ips', false );
```

Stored at once. It returns `false` when no module declares the setting (`Refusing to store <module>.<name> at <scope> scope: no module declares it.`), when it is not declared for that scope (`Refusing to store <module>.<name> at <scope> scope: it is declared for <scopes>.`), or when the value breaks the declaration's rule.

A scoped value is stored whatever it is, including `false` or a value equal to the default, because it is what stops the level inheriting. A Profile set to `false` overrides its Property's `true`.

To make a level inherit again, remove its value:

```php
\OWA\Core\CoreAPI::clearScopedSetting( 'profile', $siteId, 'base', 'anonymize_ips' );
```

### For this request only

```php
\OWA\Core\CoreAPI::setSetting( 'base', 'tracking_mode', true );
```

Changes the value in memory. `setSetting( $module, $name, $value, true )` is `persistSetting()`.

## Constants win

A setting with a constant, such as `OWA_TIMEZONE` for `base.timezone`, takes the constant's value on every boot when `owa-config.php` defines it:

- a stored value for it is not read, and `persistSetting()` refuses to store one;
- its field on a settings screen is read-only and names the constant.

The **Constant** column on [[Settings|v2-Settings]] lists them. No setting with a constant can be stored for a Property or Profile.

A module gives its own setting a constant by declaring `config_constant` (see below). `owa-config.php` defines constants only, so a setting that is not storable and has no `config_constant` can be changed only in code.

What decides a setting's install value, lowest first:

| | |
|---|---|
| 1 | The default declared in the module's `settings.php` |
| 2 | The stored value |
| 3 | The constant in `owa-config.php` |
| 4 | The `$config` array passed to `new owa( $config )`, for this request |
| 5 | `setSetting()`, for this request |

## Declaring settings: the registry

A module declares every setting it stores in `modules/<Dir>/settings.php`, which OWA reads before any module class is loaded. A setting no module declares cannot be stored install-wide. [[Writing a Module|v2-Writing-a-Module#settingsphp]] has the file's layout. Each setting's entry takes:

| Key | |
|---|---|
| `default` | The value when nothing is stored |
| `storable` | A value can be stored. Without it the setting is static: it has its default and is never read from the database |
| `autoload` | Read with the boot query. Other storable settings are read in one query the first time any of them is asked for. Implies `storable` |
| `scopes` | The levels a value can be stored at: `install`, `organization`, `property`, `profile`. Default `[ 'install' ]` |
| `type` | The control a settings screen draws: `text`, `integer`, `boolean`, `select`, `timezone` or `map` |
| `label`, `description` | The field's name and help text. The [[Settings\|v2-Settings]] reference is generated from `description` |
| `options` | A `select`'s choices |
| `min`, `max` | An `integer`'s bounds |
| `blank` | An `integer` may be left empty. The text is shown in the empty field |
| `pattern`, `pattern_problem` | A `text` value must match the regular expression. `pattern_problem` is the message when it does not |
| `keys` | A `map`'s names. Typed as `name=value` pairs, each name must be one of these |
| `secret` | The field is drawn empty, not with the stored value |
| `internal` | State OWA keeps for itself. Left out of the [[Settings\|v2-Settings]] reference |
| `config_constant` | The constant in `owa-config.php` that sets it, such as `OWA_MAXMIND_LICENSE_KEY`; it must start with `OWA_`. A config-only setting needs one to be changeable from the file. Defined, it wins as any constant does |

`is_active` and `schema_version` are added to every module and need no declaration.

A module with stored settings and no `settings.php` still loads: every row it has stored is read at boot, and a notice names the module.

### Putting settings on a screen

A screen draws the settings its **fieldsets** list. Register a fieldset in the module's `registerAdminPanels()`, and name it on the screen:

```php
public function registerAdminPanels() {

    $this->registerSettingsPage( [
        'do'        => 'maxmind_geoip.optionsGeoip',
        'title'     => \OWA\Core\CoreAPI::t( 'GeoIP' ),
        'section'   => 'Instance',
        'order'     => 10,
        'fieldsets' => [ 'maxmind_geoip.account' ],
    ] );

    $this->registerSettingsFieldSet( [
        'id'       => 'maxmind_geoip.account',
        'legend'   => \OWA\Core\CoreAPI::t( 'MaxMind Account' ),
        'settings' => [ 'db_license_key', 'db_edition' ],
    ] );
}
```

The screen's controller passes `\OWA\Module\Base\Classes\SettingsForm::pageFieldSets( 'maxmind_geoip.optionsGeoip' )` to its template, and its form posts to a controller extending `\OWA\Module\Base\Controller\OptionsUpdate` that names the module it may write (`allowedModule()`) and the screen to return to (`returnAction()`). A setting a constant governs is drawn read-only. A fieldset id without a dot is prefixed with the module's name.

## Related

- [[Settings|v2-Settings]]: every setting, its default, scopes and constant
- [[Configuration|v2-Configuration]]: `owa-config.php`
- [[Writing a Module|v2-Writing-a-Module]]
- [[Framework Overview|v2-Framework-Overview]]
