> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Home]].

A module adds code to OWA without changing OWA's own files: controllers and screens, settings, reports and their navigation, CLI commands, scheduled jobs, event handlers, entities and their tables. OWA's own modules are laid out the same way, in `modules/`: `Base` holds the core, and `CurrencyConversion`, `Domstream`, `MaxmindGeoip` and `Sqs` ship beside it. A module of your own goes in `extensions/`.

This page builds a small module, **Hello**, with a settings screen and a report.

## What a module is

A module you write is a directory under `extensions/` in the OWA directory. Create `extensions/` if it is not there. Composer autoloads `OWA\Extension\` from `extensions/`. The directory and namespace must follow PSR-4:

| | Hello |
|---|---|
| Runtime name: the settings key, and the prefix of the module's actions, views and entities | `hello` |
| Directory, PascalCase | `extensions/Hello/` |
| Namespace | `OWA\Extension\Hello` |
| Module class | `OWA\Extension\Hello\Module`, extending `\OWA\Core\Module`, in `extensions/Hello/Module.php` |

The directory is the runtime name in PascalCase: underscores are dropped and each word capitalised, so `acme_reports` is `extensions/AcmeReports/`. A directory with no `OWA\Extension\<Dir>\Module` class is not loaded, nor is one whose class does not declare its own `NAME`, and the error log names it.

`modules/` is OWA's: installing a release deletes any module directory there that the release does not ship. An install never touches `extensions/`.

### Names

OWA's modules register first. Prefix every name your module registers with its own name: its settings, entities and their tables, CLI commands, scheduled jobs, REST routes and event types, as `hello-greet` for a command and `hello_greeting` for a table. A module whose directory or `NAME` is one of OWA's, or that registers a table, CLI command, scheduled job or event type a module loaded before it registers, is refused: it is not loaded, not activated, and nothing of it is registered. The error log and **System health** name the module and the clashing name. Rename it in your module.

A module loads when its `is_active` setting is true. Activate one from **Settings → Server configuration → Modules**, or from the command line:

```bash
php cli.php cmd=activate module=hello
php cli.php cmd=deactivate module=hello
```

`activate` creates the module's tables, records its schema version and sets `is_active`. See [[Command Line Interface|v2-Command-Line-Interface]].

## The files

```
extensions/Hello/
    Module.php                               the module: what it registers
    settings.php                             the settings it stores
    Controller/ExampleSettingsController.php the settings screen's controller
    View/ExampleSettings.php                 the settings screen's view
    templates/example_settings.php           the settings screen's template
    reports/hello-dashboard.json             a report definition
```

Other directories a module may have: `Entity/` (one class per table), `Handler/` (event handlers), `Classes/`, `Metric/`, `Update/` (schema updates, `UpdateNNN.php`) and `config/` (metric and dimension declarations).

## Module.php

```php
<?php
namespace OWA\Extension\Hello;

/**
 * Hello World Module
 */
class Module extends \OWA\Core\Module {

    const NAME = 'hello';

    // The entities whose tables this module owns, by name: 'greeting' would be
    // Entity\Greeting. Hello has none.
    const ENTITIES = [];

    public function __construct() {

        $this->display_name = 'Hello World';
        $this->group = 'hello';
        $this->author = 'Peter Adams';
        $this->version = '1.0';
        $this->description = 'Hello world sample module.';
        $this->config_required = false;
        $this->required_schema_version = 1;

        parent::__construct();
    }

    /**
     * Map this module's actions to their classes, by PSR-4 class name.
     */
    public function registerActions() {

        $this->registerAction(
            'hello.exampleSettings',
            'OWA\\Extension\\Hello\\Controller\\ExampleSettingsController' );
    }

    /**
     * Puts the settings page in the options navigation, in the Instance
     * section after Base's pages.
     */
    public function registerAdminPanels() {

        $this->registerSettingsPage(array( 'do'      => 'hello.exampleSettings',
                                          'title'   => \OWA\Core\CoreAPI::t( 'Hello World!' ),
                                          'section' => 'Instance',
                                          'order'   => 30));
    }

    /**
     * The report this module ships, as a definition file: see
     * reports/hello-dashboard.json.
     */
    public function registerReports() {

        $this->registerReport( 'hello-dashboard', 'reports/hello-dashboard.json' );
    }

    public function registerNavigation() {

        // reportRef() builds the link to a registered report.
        $this->addNavigationSubGroup(
            'Hello World', $this->reportRef( 'hello-dashboard' ), \OWA\Core\CoreAPI::t( 'Hello Dashboard' ) );
    }

    /**
     * Registers event handlers.
     */
    public function _registerEventHandlers() {

    }
}
```

**`NAME`** is the runtime name. OWA reads it from the class, without building the module, and the constructor sets `$this->name` from it. **`ENTITIES`** lists the module's entities. OWA reads it from the class too, for every module directory, active or not: `cmd=tables-cleanup` leaves those tables, and `cmd=backup` puts each in the group its entity declares.

**The constructor** sets the module's details and calls `parent::__construct()` last. `display_name`, `author`, `version` and `description` are shown on the Modules screen. `required_schema_version` is the schema version this code needs: when the version recorded for the module is lower, OWA reports an update pending, and `php cli.php cmd=core-update-schema` runs the module's `Update/UpdateNNN.php` classes up to it. A module with no tables leaves it at 1.

OWA calls these hooks. Override only the ones the module uses.

| Hook | Called | What Hello registers |
|---|---|---|
| `registerActions()` | When the module is constructed | The action `hello.exampleSettings` |
| `registerAdminPanels()` | When the settings navigation is built | Its settings screen |
| `registerReports()` | When a report is needed | The report `hello-dashboard` |
| `registerNavigation()` | When the report navigation is built | A navigation entry for the report |
| `_registerEventHandlers()` | When the module is constructed | Nothing |

**Actions.** `registerAction( $name, $class )` maps an action name to a controller class. The name is `<module>.<action>`, and a request reaches it as `?do=hello.exampleSettings`. A name no module registered is answered as a missing page.

**A settings screen.** `registerSettingsPage()` adds the screen to the settings navigation:

| Key | |
|---|---|
| `do` | The action that draws the screen |
| `title` | The screen's name. The navigation shows it, and the screen receives it as `settings_page_title` for its heading |
| `section` | `Instance` (headed **Server configuration**), `Organization`, `Property` or `Observation Profile`. A screen in any other section is not shown |
| `order` | Its place in the section, lowest first |

**A report.** `registerReport( $id, $definition )` registers a report under an id. The definition is a JSON file, relative to the module's directory. The id is the report's public name: it appears in the report's URL, `?do=base.report&reportId=hello-dashboard`. An id another module already holds is refused, with a notice.

**Report navigation.** `addNavigationSubGroup( $subgroup, $ref, $label )` adds an entry to the report navigation's Reports group, visible to users with `view_reports`. `reportRef( $id )` makes the link to a registered report.

**Event handlers and entities.** Hello has none. A module with tables lists its entities in `ENTITIES`; `activate` creates their tables.

**Text.** `\OWA\Core\CoreAPI::t()` translates a string. A string with no translation in the locale in use is shown as written.

## settings.php

```php
<?php

/**
 * What this module stores: nothing. is_active and schema_version are
 * declared by OWA for every module and are not listed here.
 */
return array(

    'module' => 'hello',

    'settings' => array(),
);
```

`settings.php` declares the settings a module stores. OWA reads it before any module class is loaded. `module` is the module's runtime name, and must be given: OWA does not take it from the directory. A file that does not return both `module` and a `settings` array is ignored, and the error log says `<file> must return an array with a module name and a settings array; ignoring it.`

| The module stores | `settings.php` |
|---|---|
| Settings of its own | Required. OWA stores only declared settings |
| Only `is_active` and `schema_version` | Optional. OWA writes both when the module is installed, activated or updated, with no declaration. Hello ships the file with an empty `settings` array |

A setting the module stores is an entry under `settings`. From `modules/MaxmindGeoip/settings.php`:

```php
'db_edition' => array(
    'default'     => 'GeoLite2-City',
    'storable'    => true,
    'autoload'    => true,
    'type'        => 'select',
    'label'       => \OWA\Core\CoreAPI::t( 'Database Edition' ),
    'description' => \OWA\Core\CoreAPI::t( 'City resolves city, region and country. ...' ),
    'options'     => array( 'GeoLite2-City', 'GeoLite2-Country' ),
),
```

| Key | |
|---|---|
| `default` | The value when nothing is stored |
| `storable` | A value can be stored. Without it the setting is a constant in code, and is never read from the database |
| `autoload` | Read at boot. Without it the setting is read the first time something asks for it |
| `type`, `label`, `description`, `options` | How a settings screen draws it. A setting without them is on no screen |
| `note` | A callable, such as `[ Classes\Notes::class, 'greetingNote' ]`, given the value in force. The line it returns is shown under the field on a Property or Profile screen |
| `config_constant` | The constant that sets it from `owa-config.php`, such as `OWA_MAXMIND_LICENSE_KEY` in `modules/MaxmindGeoip/settings.php`. The name must start with `OWA_`. A setting that is not storable can be changed outside code only through its constant |

Read a setting with `\OWA\Core\CoreAPI::getSetting( 'hello', 'key' )`.

## The controller

```php
<?php
namespace OWA\Extension\Hello\Controller;

/**
 * Example Settings Controller
 */
class ExampleSettingsController extends \OWA\Core\AdminController {

    public function __construct($params) {

        parent::__construct($params);
        $this->setRequiredCapability('edit_settings');
    }

    public function action() {

        $owa_site_id = $this->resolveCurrentSiteId( $this->getParam( 'siteId' ) );
        $this->settingsChrome( array( 'siteId' => $owa_site_id ), '', \OWA\Module\Base\Classes\Cube\Cubes::propertyIdForSite( $owa_site_id ) );
        $this->setSubview('hello.exampleSettings');
    }

}
```

The class registered for the action. `\OWA\Core\AdminController` is the base for an admin screen: it requires a signed-in user.

- **The constructor** takes the request's parameters and names the capability the screen needs. A user without `edit_settings` is refused before `action()` runs.
- **`action()`** does the work. `getParam()` reads a request parameter. `set( $name, $value )` hands a value to the view.
- **`resolveCurrentSiteId()`** answers the Profile the request names, or the first Profile the user may see.
- **`settingsChrome( $params, $siteId, $propertyId )`** puts the screen in the settings layout: the Property chooser, the settings navigation and the `base.optionsHierarchy` view. Every settings screen calls it.
- **`setSubview( 'hello.exampleSettings' )`** names the view that draws the screen's body inside that layout.

## The view

```php
<?php
namespace OWA\Extension\Hello\View;

/**
 * Example Settings View
 */
class ExampleSettings extends \OWA\Core\View {

    public function __construct() {

        parent::__construct();

        $this->_setPageType( 'Administration Page' );
    }

    /**
     * Names the template. The heading comes from the title passed to
     * registerSettingsPage(), as settings_page_title.
     *
     * @param  array<string, mixed> $data the view's data: name => value
     * @return void
     */
    public function render($data) {

        $this->body->setTemplateFile('hello', 'example_settings.php');
    }
}
```

A view name `<module>.<view>` is the class `<namespace>\View\<View>`: `hello.exampleSettings` is `OWA\Extension\Hello\View\ExampleSettings`.

`render( $data )` receives what the controller set. `$this->body` is the template: `setTemplateFile( $module, $file )` picks a file from that module's `templates/`, and `$this->body->set( $name, $value )` gives the template a value.

A view that only names a template and passes values on needs no class. The controller can declare both:

```php
$this->setSubview( 'hello.exampleSettings', array(
    'template' => 'example_settings.php',
    'vars'     => array( 'greeting' ),
) );
```

`vars` lists the controller's values the template reads; `name => value` sets one directly. A View class for the same name still runs, after the declaration.

## The template

```php
<?php /** @var \OWA\Core\ViewScope $view */ ?>
<h1 class="panel_headline"><?php $view->out( $view->settings_page_title ); ?></h1>

<div id="panel">
<p><?php $view->out( \OWA\Core\CoreAPI::t( 'Hello world. This is how you create a settings page.' ) ); ?></p>
</div>
```

A template is PHP and HTML. Its values are properties of `$view`. `$view->out()` prints a value HTML-escaped. Reading a value nothing set throws an exception naming the template and the value.

`settings_page_title` is the `title` the screen was registered with. Every settings screen heads itself with `<h1 class="panel_headline">` and puts its content in `<div id="panel">`.

**A template's inline `<script>` cannot use `OWA`.** The admin and report screens load their scripts with `defer`. They run after the page is parsed, after every inline script in it. Pass what a script needs from the page as JSON instead:

| Data | In the page | Read with |
|---|---|---|
| The page's settings: URLs, the locale, its strings | `<script type="application/json" data-ui="owa:config">` | `OWA.config`, filled from it when the bundle loads (`OWA.readPageConfig()`) |
| A report's parameters | `<script type="application/json" data-ui="report:item">`, holding `dom_id` and `properties` | `OWA.report.item( dom_id )` |

A view's own script, added with `$this->setJs( $name, $path )` from a file under `public/`, is deferred too, and the page's scripts run in the order they were added.

## The report definition

```json
{
    "title": "Hello Dashboard",
    "metrics": "sessions,totalUsers,pageViews",
    "widgets": [
        {
            "type": "trend-card",
            "id": "trend",
            "container": "trend-chart",
            "title": "Traffic",
            "showTitle": true,
            "chartMetric": "sessions",
            "query": {
                "metrics": "sessions,totalUsers,pageViews",
                "dimensions": "date",
                "sort": "date"
            }
        },
        {
            "type": "grid-card",
            "id": "topPages",
            "container": "top-pages",
            "title": "Top Content",
            "query": {
                "metrics": "pageViews",
                "dimensions": "pagePath",
                "sort": "pageViews-"
            },
            "colspan": 6
        }
    ]
}
```

This definition draws two widgets: a trend card of sessions, users and page views by date, and a table card of page views by page, highest first (`-` after a sort column sorts descending). Each widget's `query` names its metrics and dimensions; [[Metrics and Dimensions|v2-Metrics-and-Dimensions]] lists them. The widget types are on [[Report Widgets|v2-Report-Widgets]].

A report also takes a `description`: one sentence saying what it shows.

The report reads the Property and date range chosen in the report header. See [[Reports|v2-Reports]].

## Rewriting a metric's input

A metric's SQL aggregates one value per row: `sum(event.revenue)`, `count(event.id)`, or `sum(CASE WHEN <condition> THEN 1 ELSE 0 END)` for a count with a condition. Two filters receive that value, the input, as an SQL expression, before it is aggregated. The aggregate, the condition and the `COALESCE` around them stay OWA's.

| Filter | Runs | Value it is given |
|---|---|---|
| `currency_amount_sql` | First, for each metric whose data type is `currency` | The amount as reported: the row's amount in its own currency's major units, in minor units of the Property's currency. ¥1000 on a USD Property is 100000 |
| `metric_input_sql.<metricName>` | Second, for every metric, such as `metric_input_sql.pageViews` | What `currency_amount_sql` returned, or else the metric's column, or `1` for a count with a condition |

Both are given the same context array after the value:

| Key | |
|---|---|
| `definition` | The metric's declaration from `config/metrics.php`, with `name`, `data_type`, `metric_type`, `column` and `condition`. Empty for a metric declared as a class |
| `name`, `data_type` | The metric's name and data type |
| `table_alias` | The alias the query gives the Property's table: `event` |
| `column` | The metric's column, qualified: `event.revenue` |
| `currency_column` | `event.currency`, or null for a table with no currency column |
| `date_column` | The row's day, `event.yyyymmdd`, or null for a table with no partition column |
| `property_id` | The Property the query is of, or `''` |
| `property_currency` | The Property's **Currency**, such as `USD` |

Return an SQL expression with one value per row. It is placed inside the aggregate, so it must not aggregate itself. Only an active module's filters are registered.

The Currency Conversion module (`modules/CurrencyConversion`, see [[Currency Conversion|v2-Currency-Conversion]]) answers `currency_amount_sql`. It multiplies the amount as reported by the ratio of two rates, each a scalar subquery on its rates table's key, and leaves the amount as reported where a rate is missing. Its callbacks are static, so registering them twice registers them once:

```php
public function registerFilters() {

    $this->registerFilter( 'currency_amount_sql', Classes\Conversion::class . '::amountSql' );
    $this->registerFilter( 'currency_conversion_status', Classes\Conversion::class . '::status' );
}
```

```php
public static function amountSql( $sql, $context = [] ) {

    $property = \OWA\Module\Base\Classes\Currency::normalize( $context['property_currency'] ?? '' );

    // Nothing to convert by: the amount as reported.
    if ( $property === '' || empty( $context['currency_column'] ) || empty( $context['date_column'] ) ) {

        return $sql;
    }

    // Base's value is round(<amount>); the ratio goes inside, so the amount is rounded once.
    $amount = self::unrounded( $sql ) ?? $sql;

    return sprintf( 'round((%s) * %s)', $amount,
        self::factorSql( $context['currency_column'], $context['date_column'], $property ) );
}
```

The Property's Details screen shows a line under **Currency** saying how revenue in other currencies is added. A module that changes it answers `currency_conversion_status`, which is given `null` and the chosen currency code, with the line to show. With no answer, the line is OWA's: "Revenue in other currencies is added as reported, without conversion." The Currency Conversion module answers that conversion is on, or that the currency is not one the European Central Bank publishes.

## Adding a System Health section

The **System health** screen shows Base's sections, then each active module's. A module adds its own through the `system_health_sections` filter, which is given the modules' sections so far, keyed by name, and returns them with its own added. A key Base uses, such as `scheduler`, is not taken. `SystemHealth::section()` makes a section from a title and its findings, and `SystemHealth::finding()` makes a finding from a level (`red`, `yellow` or `green`), a label, a sentence and, optionally, a command to run. The section's level is its worst finding's.

```php
public function registerFilters() {

    $this->registerFilter( 'system_health_sections', $this, 'systemHealthSection' );
}

public function systemHealthSection( $sections ) {

    $H = \OWA\Module\Base\Classes\SystemHealth::class;

    $sections['example'] = $H::section( \OWA\Core\CoreAPI::t( 'Example' ), [
        $H::finding( 'green', \OWA\Core\CoreAPI::t( 'Lookups' ), \OWA\Core\CoreAPI::t( 'No lookup has failed.' ) ),
    ] );

    return $sections;
}
```

The MaxMind GeoIP module's **GeoIP** section is one: its `Module::systemHealthSection()`.

## Adding a spam rule

A module changes which [[spam rules|v2-Spam-Detection]] run with the `spam_rule_sets` filter (see [[Filters|v2-Filters]]). It receives set name => list of rule class names for the level being scored (`normal` or `strict`), and the sets it returns are the ones that run.

A rule is a class extending `OWA\Module\Base\Classes\Spam\Rule`:

| Constant or method | |
|---|---|
| `NAME` | Upper case, as System health and `spam_rules` show it |
| `SET` | The set it belongs to |
| `POINTS` | One decimal place; may be negative |
| `test( $event, array $headers )` | `true` when the request meets the rule. `$event` has the derived properties (geolocation, the parsed agent, the page's host); `$headers` has the request's headers by lower-case name, `''` for one the request did not carry |

## Changes from 1.x

A 1.x module, in a lowercase directory with a `module.php`, is not loaded, and the error log names it. A third-party module is in `extensions/`, namespace `OWA\Extension\`, not in `modules/`.
