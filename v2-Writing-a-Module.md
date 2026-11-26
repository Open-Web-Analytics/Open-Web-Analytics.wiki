> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Home]].

A module adds code to OWA without changing OWA's own files: controllers and screens, settings, reports and their navigation, CLI commands, scheduled jobs, event handlers, entities and their tables. OWA's own code is laid out the same way: `Base` holds the core, and `Domstream`, `MaxmindGeoip` and `Sqs` ship beside it.

This page builds a small module, **Hello**, with a settings screen and a report. It was the example module in the repository until 2.0; its code is kept here instead.

## What a module is

A module is a directory under `modules/`. Composer autoloads `OWA\Module\` from `modules/`, so the directory and namespace follow PSR-4:

| | Hello |
|---|---|
| Runtime name: the settings key, and the prefix of the module's actions, views and entities | `hello` |
| Directory, PascalCase | `modules/Hello/` |
| Namespace | `OWA\Module\Hello` |
| Module class | `OWA\Module\Hello\Module`, in `modules/Hello/Module.php` |

The directory is the runtime name in PascalCase: underscores are dropped and each word capitalised, so `maxmind_geoip` is `modules/MaxmindGeoip/`. A directory with no `OWA\Module\<Dir>\Module` class is not loaded, and the error log names it. That includes a 1.x module in a lowercase directory with a `module.php`.

A module loads when its `is_active` setting is true. Activate one from **Settings → Server configuration → Modules**, or from the command line:

```bash
php cli.php cmd=activate module=hello
php cli.php cmd=deactivate module=hello
```

`activate` creates the module's tables, records its schema version and sets `is_active`. See [[Command Line Interface|v2-Command-Line-Interface]].

## The files

```
modules/Hello/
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
namespace OWA\Module\Hello;


//
// Open Web Analytics - An Open Source Web Analytics Framework
//
// Copyright 2006 Peter Adams. All rights reserved.
//
// Licensed under GPL v2.0 http://www.gnu.org/copyleft/gpl.html
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//
// $Id$
//


/**
 * Hello World Module
 * 
 * @author      Peter Adams <peter@openwebanalytics.com>
 * @copyright   Copyright &copy; 2006 Peter Adams <peter@openwebanalytics.com>
 * @license     http://www.gnu.org/copyleft/gpl.html GPL v2.0
 * @category    owa
 * @package     owa
 * @version        $Revision$
 * @since        owa 1.0.0
 */

class Module extends \OWA\Core\Module {


    public function __construct() {

        $this->name = 'hello';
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
     * Map this module's actions to their classes.
     *
     * Without this an action resolves through the legacy path, which rebuilds a
     * class name and a file path out of the request's own `do` parameter. Naming
     * the class here keeps CoreAPI::performAction() on the registered branch,
     * and is what a module should do.
     *
     * The path argument is empty: the class name is the PSR-4 name, so Composer
     * autoloads it and needs no path.
     */
    public function registerActions() {

        $this->registerAction(
            'hello.exampleSettings',
            'OWA\\Module\\Hello\\Controller\\ExampleSettingsController' );
    }

    /**
     * Puts the settings page in the options navigation, in the Instance
     * section after Base's pages: the nav drops a section it does not build.
     */
    public function registerAdminPanels() {

        $this->registerSettingsPage(array( 'do'      => 'hello.exampleSettings',
                                          'title'   => \OWA\Core\CoreAPI::t( 'Hello World!' ),
                                          'section' => 'Instance',
                                          'order'   => 30));


        return;

    }

    /**
     * The report this module ships.
     *
     * A definition file, which is how a module adds a report -- see
     * reports/hello-dashboard.json. This example previously pointed its
     * navigation at hello.reportDashboard and hello.reportSearchterms, neither
     * of which was registered anywhere, so both links errored: the module a
     * third party copies was demonstrating a shape that does not work.
     */
    public function registerReports() {

        $this->registerReport( 'hello-dashboard', 'reports/hello-dashboard.json' );
    }

    public function registerNavigation() {

        // reportRef() builds the link to a registered report, so the nav cannot
        // name a report that does not exist.
        $this->addNavigationSubGroup(
            'Hello World', $this->reportRef( 'hello-dashboard' ), \OWA\Core\CoreAPI::t( 'Hello Dashboard' ) );
    }

    /**
     * Registers Event Handlers with queue queue
     *
     */
    public function _registerEventHandlers() {


        return;

    }

    public function _registerEntities() {

        //$this->entities[] = 'myentity';
    }


}


?>
```

**The constructor** names the module and calls `parent::__construct()` last. `name` is the runtime name. `display_name`, `author`, `version` and `description` are shown on the Modules screen. `required_schema_version` is the schema version this code needs: when the version recorded for the module is lower, OWA reports an update pending, and `php cli.php cmd=core-update-schema` runs the module's `Update/UpdateNNN.php` classes up to it. A module with no tables leaves it at 1.

OWA calls these hooks. Override only the ones the module uses.

| Hook | Called | What Hello registers |
|---|---|---|
| `registerActions()` | When the module is constructed | The action `hello.exampleSettings` |
| `registerAdminPanels()` | When the settings navigation is built | Its settings screen |
| `registerReports()` | When a report is needed | The report `hello-dashboard` |
| `registerNavigation()` | When the report navigation is built | A navigation entry for the report |
| `_registerEventHandlers()` | When the module is constructed | Nothing |
| `_registerEntities()` | When the module is constructed | Nothing |

**Actions.** `registerAction( $name, $class )` maps an action name to a controller class. The name is `<module>.<action>`, and a request reaches it as `?do=hello.exampleSettings`. A name no module registered is answered as a missing page: the legacy path the comment on `registerActions()` mentions was removed in 2.0.

**A settings screen.** `registerSettingsPage()` adds the screen to the settings navigation:

| Key | |
|---|---|
| `do` | The action that draws the screen |
| `title` | The screen's name. The navigation shows it, and the screen receives it as `settings_page_title` for its heading |
| `section` | `Instance` (headed **Server configuration**), `Organization`, `Property` or `Observation Profile`. A screen in any other section is not shown |
| `order` | Its place in the section, lowest first |

**A report.** `registerReport( $id, $definition )` registers a report under an id. The definition is a JSON file, relative to the module's directory. The id is the report's public name: it appears in the report's URL, `?do=base.report&reportId=hello-dashboard`. An id another module already holds is refused, with a notice.

**Report navigation.** `addNavigationSubGroup( $subgroup, $ref, $label )` adds an entry to the report navigation's Reports group, visible to users with `view_reports`. `reportRef( $id )` makes the link to a registered report.

**Event handlers and entities.** Hello has none. A module with tables lists its entity classes in `_registerEntities()`; `activate` creates their tables.

**Text.** `\OWA\Core\CoreAPI::t()` translates a string. A string with no translation in the locale in use is shown as written.

## settings.php

```php
<?php

/**
 * What this module stores, and what boot needs of it.
 *
 * Read from disk before any module object exists -- see
 * Core\Module::settingsRegistry() for why that is forced rather than chosen.
 *
 * The example module, and it stores nothing. Saying so explicitly is part of
 * what it demonstrates: a module with no settings still ships a declaration.
 *
 * Declaring nothing is not the same as saying nothing. Without this file the
 * module is undeclared, and the boot query falls back to loading EVERY row it
 * owns -- a clause that exists so third-party modules keep working and that is
 * meant to be removed. An empty settings array states that there is nothing to
 * load.
 *
 * is_active and schema_version are NOT here. Core\Module::settingsRegistry()
 * adds those to every module, from mechanicalSettings().
 */
return array(

    'module' => 'hello',

    'settings' => array(),
);
```

`settings.php` declares the settings a module stores. OWA reads it before any module class is loaded, because whether a module loads at all is a stored setting. `module` is the runtime name: OWA cannot derive it from the directory, since `maxmind_geoip` and `maxmindGeoip` both map to `MaxmindGeoip`.

**Ship the file when the module has settings of its own.** OWA stores only declared settings, and this file is where a module declares them. `is_active` and `schema_version` are OWA's own bookkeeping, written when the module is installed, activated or updated: they need no declaration, and a module with no settings of its own can be activated without the file.

A module that stores nothing may still ship one with an empty `settings` array, as Hello does. It tells boot there is nothing else to load for the module.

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
| `config_constant` | The constant that sets it from `owa-config.php`, such as `OWA_MAXMIND_LICENSE_KEY` in `modules/MaxmindGeoip/settings.php`. The name must start with `OWA_`. A setting that is not storable needs one to be changeable outside code: `owa-config.php` defines constants only |

Read a setting with `\OWA\Core\CoreAPI::getSetting( 'hello', 'key' )`.

## The controller

```php
<?php
namespace OWA\Module\Hello\Controller;


//
// Open Web Analytics - An Open Source Web Analytics Framework
//
// Copyright 2006 Peter Adams. All rights reserved.
//
// Licensed under GPL v2.0 http://www.gnu.org/copyleft/gpl.html
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//
// $Id$
//


/**
 * Example Settings/Options Controller
 * 
 * @author      Peter Adams <peter@openwebanalytics.com>
 * @copyright   Copyright &copy; 2006 Peter Adams <peter@openwebanalytics.com>
 * @license     http://www.gnu.org/copyleft/gpl.html GPL v2.0
 * @category    owa
 * @package     owa
 * @version        $Revision$
 * @since        owa 1.3.0
 */

class ExampleSettingsController extends \OWA\Core\AdminController {

    public function __construct($params) {

        parent::__construct($params);
        $this->type = 'options';
        $this->setRequiredCapability('edit_settings');
    }

    public function action() {

        // add data to container
        $owa_site_id = $this->resolveCurrentSiteId( $this->getParam( 'siteId' ) );
        $this->set( 'hierarchy_tier', 0 );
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

`$this->type = 'options'` and `hierarchy_tier` are left over from 1.x and are not read. A new module can leave them out.

## The view

```php
<?php
namespace OWA\Module\Hello\View;


//
// Open Web Analytics - An Open Source Web Analytics Framework
//
// Copyright 2006 Peter Adams. All rights reserved.
//
// Licensed under GPL v2.0 http://www.gnu.org/copyleft/gpl.html
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//
// $Id$
//


/**
 * Options View
 *
 * @author      Peter Adams <peter@openwebanalytics.com>
 * @copyright   Copyright &copy; 2006 Peter Adams <peter@openwebanalytics.com>
 * @license     http://www.gnu.org/copyleft/gpl.html GPL v2.0
 * @category    owa
 * @package     owa
 * @version        $Revision$
 * @since        owa 1.0.0
 */

class ExampleSettings extends \OWA\Core\View {

    public function __construct() {

        parent::__construct();

        $this->_setPageType( 'Administration Page' );
    }

    /**
     * Names the template. The heading is not set here: Core\View hands every
     * registered settings page its title as settings_page_title, from
     * Module::registerSettingsPage(), so the page and its nav link carry the
     * same name. A value of the view's own goes to the template with
     * $this->body->set( $name, $value ).
     *
     * @param  array<string, mixed> $data the view's data, View::$data: name => value
     * @return void
     */
    public function render($data) {

        $this->body->setTemplateFile('hello', 'example_settings.php');
    }


}
```

A view name `<module>.<view>` is the class `OWA\Module\<Dir>\View\<View>`: `hello.exampleSettings` is `OWA\Module\Hello\View\ExampleSettings`.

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

A template is PHP and HTML. Its values are properties of `$view`. `$view->out()` prints a value HTML-escaped. Reading a value nothing set throws an exception naming the template and the value, so a template does not render a blank in its place.

`settings_page_title` is the `title` the screen was registered with. Every settings screen heads itself with `<h1 class="panel_headline">` and puts its content in `<div id="panel">`.

**A template's inline `<script>` cannot use `OWA`.** The admin and report screens load their scripts with `defer`, so they run once the page is parsed, after every inline script in it. What a script needs from the page is handed over as JSON instead, as OWA's own templates do:

| Data | In the page | Read with |
|---|---|---|
| The page's settings: URLs, the locale, its strings | `<script type="application/json" data-ui="owa:config">` | `OWA.config`, filled from it when the bundle loads (`OWA.readPageConfig()`) |
| A report's parameters | `<script type="application/json" data-ui="report:item">`, holding `dom_id` and `properties` | `OWA.report.item( dom_id )`, which makes the report object the first time it is asked for |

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

A report is a definition, not a controller. This one draws two widgets: a trend card of sessions, users and page views by date, and a table card of page views by page, highest first (`-` after a sort column sorts descending). Each widget's `query` names its metrics and dimensions; [[Metrics and Dimensions|v2-Metrics-and-Dimensions]] lists them. The widget types are in the table under [Building a report](v2-Reports#building-a-report).

A report also takes a `description`, one sentence saying what it shows. OWA's own reports all have one.

The report reads the Property chosen in the report header, for the date range chosen there, like every other report. See [[Reports|v2-Reports]].
