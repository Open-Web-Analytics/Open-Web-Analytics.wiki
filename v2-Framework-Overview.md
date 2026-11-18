> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Framework Overview|Framework-Overview]].

How OWA 2.0 boots and the objects it is built from. Building a module on top of them is on [[Writing a Module|v2-Writing-a-Module]].

## Namespaces and layout

Composer autoloads OWA's classes by PSR-4. A class's namespace is its path.

| Namespace | Directory | Holds |
|---|---|---|
| `OWA\Core` | `Core/` | The framework: `Caller`, `CoreAPI`, `Controller`, `View`, `Entity`, `Module`, `Db`, `RequestContainer`, `Lib`, `Env` |
| `OWA\Core\Db` | `Core/Db/` | The database drivers: `PdoMysql`, `Mysql` |
| `OWA\Core\Controller`, `OWA\Core\View` | `Core/Controller/`, `Core/View/` | Base classes for CLI, Ajax and install controllers, and admin, CLI, mail and REST views |
| `OWA\Core\Validation` | `Core/Validation/` | Form validators |
| `OWA\Module\<Dir>` | `modules/<Dir>/` | A module. `Module.php` is its `OWA\Module\<Dir>\Module` class |
| `OWA\Module\<Dir>\Controller`, `\View`, `\Entity`, `\Classes`, `\Handler`, `\Metric`, `\Update` | `modules/<Dir>/Controller/` and so on | One class per file |

A module's directory is its runtime name in PascalCase: `maxmind_geoip` is `modules/MaxmindGeoip/`. The runtime name stays lowercase in settings keys, action names (`base.optionsGeneral`) and entity names (`base.site`).

Without `vendor/`, `owa_env.php` registers the same two PSR-4 prefixes for OWA's own classes, so the installer can say the dependencies are missing.

## Entry points

Every entry point includes `owa.php` (or `owa_env.php`, which loads the autoloader), then constructs `owa` with a request type:

| File | Request type | Serves |
|---|---|---|
| `log.php` | `tracking` | Beacons. It answers the browser first, then boots OWA and logs the event |
| `index.php` | `ui` | The admin and report screens |
| `api/index.php` | `rest` | The REST API. See [[REST API\|v2-REST-API]] |
| `cli.php` | `cli` | The command line. Refuses to run from a web server. See [[Command Line Interface\|v2-Command-Line-Interface]] |
| `install.php` | `install` | The installer |

`\OWA\Core\RequestType` holds these names. A server's role decides which request types it serves: see [[Server Roles|v2-Server-Roles]].

## Boot

`owa` (in `owa.php`) extends `\OWA\Core\Caller`. Its constructor is the boot:

1. The settings object is built: Base's defaults, then `owa-config.php`, then every module's `settings.php`, then the constants from `owa-config.php`.
2. The request type is set, and the server role checks it. A request the role does not serve, or a configuration it cannot run on, is refused here.
3. Stored settings are read from the database, unless the role has no database, `OWA_USE_STATIC_CONFIG_ONLY` is set, `owa-config.php` is missing, or the installer is running.
4. The timezone is set.
5. The caller's `$config` is applied over the settings, for this request.
6. The error handler is set, and messages logged before it are written.
7. The service layer loads the active modules, then their filters, entities, metrics, dimensions and event processors, then the current user.
8. An `init` event is dispatched.

Then the entry point asks for the response: `handleRequest()` for a screen or command, `handleRestRequest()` for the REST API.

`owa::singleton( $config )` answers the one `owa` of the process, and applies `$config` on its first call only. Using OWA from another PHP application is on [[Invocation|v2-Invocation]].

## Service layer

`\OWA\Core\CoreAPI::serviceSingleton()` answers the `\OWA\Module\Base\Classes\Service` of the process, which holds:

| | Reached with | |
|---|---|---|
| The request | `$service->request`, `CoreAPI::requestContainerSingleton()` | A `\OWA\Core\RequestContainer`: the request's parameters with OWA's prefix removed (`getParam()`, `getAllOwaParams()`), cookies, server variables, the visitor's state, and the time the request arrived |
| The current user | `CoreAPI::getCurrentUser()` | A `\OWA\Module\Base\Classes\ServiceUser`: `getRole()`, `getUserData()`, `isCapable( $capability, $siteId )`, `isAuthenticated()` |
| Modules | `$service->modules`, `$service->getModule( 'base' )` | Every active module, by runtime name |
| Maps | `$service->getMapValue( $map, $name )` | What modules registered: actions, CLI commands, scheduled jobs, reports, event processors, implementations. REST routes are in `$service->getRestApiRoute()` |

`CoreAPI::getRequestParam( $name )` reads one request parameter. `CoreAPI::isCurrentUserCapable( $capability, $siteId )` asks the current user. See [[User Permissions|v2-User-Permissions]].

## CoreAPI

`\OWA\Core\CoreAPI` is a class of static methods, callable from anywhere once OWA has booted:

| For | Methods |
|---|---|
| Settings | `getSetting()`, `setSetting()`, `persistSetting()`, `setScopedSetting()`, `clearScopedSetting()`, `getSiteSetting()`, `getEffectiveSettings()`. See [[Settings API\|v2-Settings-API]] |
| The singletons | `serviceSingleton()`, `configSingleton()`, `dbSingleton()`, `errorSingleton()`, `requestContainerSingleton()`, `cacheSingleton()` |
| Building objects | `entityFactory( 'base.site' )`, `metricFactory()`, `viewFactory()`, `moduleFactory()`, `supportClassFactory()`, `validationFactory()` |
| Requests | `handleRequest()`, `performAction()`, `handleRestRequest()`, `getRequestParam()`, `setRequestParam()` |
| Users | `getCurrentUser()`, `isCurrentUserCapable()`, `isCurrentUserAuthenticated()`, `getCapabilities()` |
| Events and filters | `logEvent()`, `getEventDispatch()`, `registerFilter()`, `filter()`. See [[Event Handlers\|v2-Event-Handlers]] and [[Filters\|v2-Filters]] |
| Jobs | `enqueueJob()`. See [[Scheduled Jobs\|v2-Scheduled-Jobs]] |
| Logging | `debug()`, `notice()`, `error()` |
| Text | `t()`, `tn()` |
| Tracking tags | `getJsTrackerBundleTag( $siteId )`, `getJsTrackerTag()` |

## Requests and actions

A screen or command is an **action**, named `<module>.<action>`, which a module maps to a controller class with `registerAction()`. `index.php?do=base.optionsGeneral` runs the controller registered as `base.optionsGeneral`; `cli.php cmd=<command>` runs the action a module registered for that command.

`performAction()` looks the name up in the action map. A name nothing registered gets a 404, and a name not shaped `<module>.<action>` a 400. The controller's `doAction()` checks the user's capability and, where required, the nonce, runs its validations, then runs `action()` (or `errorAction()` when a validation failed), and returns a view to render or a redirect. A REST route is registered with `registerRestApiRoute()`, and its controller runs the same way.

## Settings

`CoreAPI::configSingleton()` answers the `\OWA\Module\Base\Classes\Settings` of the process: every module's settings, from declared defaults, stored values and `owa-config.php` constants. Read and write them through CoreAPI. See [[Settings API|v2-Settings-API]], and [[Settings|v2-Settings]] for every setting.

`owa-config.php` is written by the installer and is not part of the release, so an upgrade does not overwrite it. See [[Configuration|v2-Configuration]].

## Database access

`CoreAPI::dbSingleton()` answers the connection of the process, a `\OWA\Core\Db`. With `db_type` `mysql`, it is `\OWA\Core\Db\PdoMysql` where `pdo_mysql` is loaded, else `\OWA\Core\Db\Mysql` (mysqli). It builds queries (`selectFrom()`, `selectColumn()`, `where()`, `getAllRows()`) with bound values, and runs schema changes for updates. Code that reads or writes one row of a table uses an entity (`CoreAPI::entityFactory()`). See [[Database Access|v2-Database-Access]] and [[Entities|v2-Entities]].

## Error log

`CoreAPI::errorSingleton()` answers the `\OWA\Module\Base\Classes\Error` of the process, which writes OWA's log: `logs/errors_<hash>.txt` in the data directory, and the terminal as well under the CLI. Log through CoreAPI:

```php
\OWA\Core\CoreAPI::debug( 'Bundle published.' );
\OWA\Core\CoreAPI::notice( sprintf( 'Profile %s has no Property.', $siteId ) );
\OWA\Core\CoreAPI::error( 'The queue could not be read.' );
```

Notices and above are written. Debug lines are written only when `OWA_DEBUG` is true in `owa-config.php`, which also sends PHP's own errors to the log. See [[Troubleshooting|v2-Troubleshooting]].

A class that extends `\OWA\Core\Base` has the error log as `$this->e`, the settings as `$this->c`, and Base's settings as an array in `$this->config`.

## Extension points

1.x looked in `plugins/` for database drivers and validators. 2.0 reads no `plugins/` directory; each is a class an autoloader can find, such as one a module's `composer.json` declares.

| To add | Provide |
|---|---|
| A database driver | A class `owa_db_<type>` extending `\OWA\Core\Db`, and `OWA_DB_TYPE` set to `<type>`. Without one the log says `No database driver for <type>` |
| A form validator | `\OWA\Core\Validation\<Name>` is OWA's own. Another is a class `owa_<name>Validation` |
| A geolocation service | A `geolocation` filter. The MaxMind GeoIP module registers one |
| A tracking queue backend | `registerImplementation( 'event_queue_types', '<type>', $class )`, as the AWS SQS module does |
| Screens, commands, REST routes, jobs, reports, entities, event handlers | A module: see [[Writing a Module\|v2-Writing-a-Module]] |

Authentication is not pluggable: `\OWA\Core\Auth::get_instance()` always answers a `\OWA\Core\Auth`.

## What replaced the 1.x names

2.0 has no `owa_*` class names and no alias bridge. Code that uses one gets "class not found". The path and version constants (`OWA_PATH`, `OWA_VERSION` and the rest) are gone too: see [[Changes from 1.x|v2-Changes-from-1.x#removed-in-20]].

| 1.x | 2.0 |
|---|---|
| `owa_caller` | `\OWA\Core\Caller`. `owa` extends it |
| `owa_coreAPI` | `\OWA\Core\CoreAPI` |
| `owa_service` | `\OWA\Module\Base\Classes\Service` |
| `owa_requestContainer` | `\OWA\Core\RequestContainer` |
| `owa_serviceUser` | `\OWA\Module\Base\Classes\ServiceUser` |
| `owa_settings` | `\OWA\Module\Base\Classes\Settings` |
| `owa_db_mysql` | `\OWA\Core\Db\Mysql`, or `\OWA\Core\Db\PdoMysql` |
| `owa_error` | `\OWA\Module\Base\Classes\Error` |
| `owa_cache`, and the File Cache and Memcached modules | `\OWA\Module\Base\Classes\Cache`, which keeps values for the rest of the request only |
| `owa_auth` | `\OWA\Core\Auth` |
| `owa_eventDispatch` | `\OWA\Module\Base\Classes\EventDispatch` |
| `owa_base`, `owa_entity`, `owa_module`, `owa_controller`, `owa_view`, `owa_lib` | `\OWA\Core\Base`, `\OWA\Core\Entity`, `\OWA\Core\Module`, `\OWA\Core\Controller`, `\OWA\Core\View`, `\OWA\Core\Lib` |

`tests/fixtures/legacy_class_names.json` in the repository lists every retired name.

CoreAPI methods removed in 2.0:

| 1.x method | 2.0 |
|---|---|
| `persistSiteSetting()` | `setScopedSetting( 'profile', $siteId, … )` |
| `getSiteSettings()` | `getEffectiveSettings( 'profile', $siteId )` |
| `rawEntityFactory()` | `entityFactory()` |
| `displaySubView()` | `subViewFactory( $view )->assembleView( $data )` |
| `getInstance( $class, $path )` | `$class::getInstance()` |
| `implementationFactory()` | `serviceSingleton()->getMapValue( $group, $name )` |
| `moduleRequireOnce()`, `moduleSpecificFactory()` | None: classes are autoloaded. The factories build PSR-4 names only |
| `executeApiCommand()` | A REST route. The `do=` API is removed |
| `getCurrentUserApiKey()`, `signRequestUrl()` | None. The API key and request signature are refused; see [[Application Passwords\|v2-Application-Passwords]] |
| `getGoalManager()` | None. Goals are goal event definitions, the entity `base.goal_event_definition` |
| `getRegisteredDomain()` | None. 2.0 does not look up the visitor's host |
| `appNs()` | None. OWA's own names have no prefix |
| `displayImage()` | None. Removed with the P3P policy |
| `getNavSort()`, `profile()`, `profileDisplay()`, `summarize()` | None |

`Caller` lost `placeHelperPageTags()`, `handleHelperPageTagsRequest()`, `handleRequestFromUrl()` and `setErrorHandler()`. For a tracking tag, use `CoreAPI::getJsTrackerBundleTag()`.
