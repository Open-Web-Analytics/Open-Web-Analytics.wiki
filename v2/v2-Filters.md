> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Filters]].

A filter lets a module change a value OWA is about to use: a tracking property, the events a beacon is saved as, a navigation list, the spam rules that run. OWA passes the value through every callback registered for the filter's name, each receiving what the one before it returned, and uses what the last returns. To react to something rather than change a value, use an [[event handler|v2-Event-Handlers]].

## Registering a filter

In the module's `registerFilters()`:

```php
public function registerFilters() {

    $this->registerFilter( 'tracker_bundle_config', $this, 'addToBundle', 99 );
    $this->registerFilter( 'report_row_actions', $this, 'addRowActions' );
}

public function addRowActions( $actions ) {

    $actions['recordings'] = [ /* ... */ ];

    return $actions;
}
```

`registerFilter( $filter_name, $handler, $method = '', $priority = 10 )`:

| Argument | |
|---|---|
| `$handler` | An object; a static method as `'Class::method'`; a class name, which is instantiated with no arguments; or a class in the module's `Filter/` directory, by name |
| `$method` | The method called, when `$handler` is not `'Class::method'` |
| `$priority` | Lower runs first. Callbacks of equal priority run in the order registered |

`\OWA\Core\CoreAPI::registerFilter( $filter_name, $callable, $priority = 10 )` does the same from anywhere. The same callback registered twice for one filter runs once.

`registerFilters()` is called once every active module has been constructed. A filter that fires earlier, while modules are being constructed, has already run by then: see `tracking_properties_regular` below.

## The callback

The callback receives the value as its first argument, and any context the filter passes after it. It returns the value, changed or not. Only the value is chained: every callback receives the same context.

Return the value even when it does not apply to you. A callback that returns nothing passes `null` to the rest.

To run a filter of your own: `$value = \OWA\Core\CoreAPI::filter( 'acme.plan_names', $value, $context );`.

## Filters OWA runs

### Tracking

In the order a beacon meets them:

| Filter | Value | Context | Runs |
|---|---|---|---|
| `ingest.request.pre` | The request's `owa_` parameters, as an array | — | In `log.php`, before the allowlist of properties a beacon may set. A name not on the allowlist, such as one an older tracker sends, can be admitted only here |
| `ingest.request.post` | The event | — | In `log.php`, once the event is built, before it is logged |
| `ingest.edge.pre` | The event | — | In `CoreAPI::logEvent()`, before the request's own properties (IP address, user agent, receipt time) are read |
| `ingest.edge.post` | The event | — | After them, and after the edge checks, before the event is queued or processed. The last point that can read the request: a queued event is processed later, possibly on another server |
| `ingest.property.pre` | The event | — | In `base.processRequest`, before any property is resolved |
| `<property name>` | The property's value | The event | As each property is resolved. One filter per property in the tracking property registry, named as the property is: `os`, `page_location`, `HTTP_USER_AGENT`, `ip_address` and so on. The registry's own callbacks for the property run at priority 0. The value is converted back to the property's type afterwards |
| `ingest.property.post` | The event | — | Every property resolved, before it is dispatched |
| `post_processed_tracking_event` | The event | — | Immediately after `ingest.property.post`. Not run for an event with `do_not_log` set |
| `tracking_events_pre_save` | The list of events the beacon will be saved as | — | When the event is stored. See below |
| `geolocation` | `ip_address`, `city`, `country`, `state`, `country_code`, `latitude`, `longitude` | — | When an IP address is looked up, while `geolocation_lookup` is on. The Maxmind GeoIP module fills it at priority 0 while it is active |
| `spam_rule_sets` | Rule set name => list of rule class names | The `spam_detection` level | When a beacon is scored. The sets returned are the ones that run. See [[Spam Detection\|v2-Spam-Detection]] |

`ingest.request.*`, `ingest.edge.*` and the filters of the properties read from the request run for every tracking event. The rest run only for events Base processes, not for an event a module routes to its own processor. The properties, and which events carry each, are on [[Event Properties|v2-Event-Properties]].

### The events a beacon is saved as

`tracking_events_pre_save` receives a list holding the incoming event. Each callback may change an event in the list or append events to it, and everything in the list that comes out is written to `owa_event_raw` in one transaction.

| Priority | Callback | |
|---|---|---|
| 10 | `MaterializedEvents::sessionStart`, `::firstVisit` | Append `session_start` and `first_visit` when the event carries the flag for them |
| 50 | `PurchaseDeduplication::drop` | Removes a purchase whose transaction id its Profile already has |
| 100 | `GoalMarking::mark` | Appends a goal event for each goal event definition an event in the list meets. An event appended above priority 100 is not judged |

**A callback must decide from the list and the site's configuration only.** A beacon whose write failed is processed again from the queue, and must produce the same list, with the same ids.

### Configuration lists

Each of these files is read from `conf/`, overlaid by a file of the same name in the data directory's `conf/` (`owa-data/conf/`) when OWA may run it, then filtered. See [[File System Permissions|v2-File-System-Permissions#the-data-directory]]:

| Filter | File | |
|---|---|---|
| `tracking.search_engine_registry` | `searchengines.php` | Search engines, for channels and search terms |
| `tracking.social_network_registry` | `socialnetworks.php` | Social networks |
| `tracking.ai_assistant_registry` | `aiassistants.php` | AI assistants |
| `tracking.video_site_registry` | `videosites.php` | Video sites |
| `tracking.shopping_site_registry` | `shoppingsites.php` | Shopping sites |
| `beacon.compat` | `beacon_compat.php` | The event and property names older trackers send, and what they are renamed to |
| `cube.columns` | `cube_columns.php` | How each derived cube column is filled. A column the cube does not declare is a fatal error |

The channel rules, `channels.php`, are not filtered: a file in `owa-data/conf/` replaces them. See [[Channels and Attribution|v2-Channels-and-Attribution]].

### Tracking bundles and tags

| Filter | Value | Context | Runs |
|---|---|---|---|
| `tracker_bundle_config` | `[ 'options' => …, 'features' => …, 'plugins' => … ]` | The Profile's `site_id` | When a Profile's tracking bundle is built. The Domstream module adds its recorder here |
| `tracker_feature_labels` | Tracker command => label, such as `trackClicks` => `Clicks` | — | When the Tracking Tag screen lists what a Profile's bundle records |

See [[Tracking Tag|v2-Tracking-Tag]].

### Reports

| Filter | Value | Context | Runs |
|---|---|---|---|
| `report_row_actions` | Row action name => action | — | When a report's table offers actions on a row. See [[Reports\|v2-Reports]] |
| `report_links` | A `report-links` widget's links | The report id, the widget id | When a report with a `report-links` widget is drawn |

### Navigation

| Filter | Value | Context | Runs |
|---|---|---|---|
| `nav_reports` | One group of the report navigation, sorted | The group name | When the report navigation is built |
| `nav_settings` | The settings screens, by section | — | When the settings navigation is built |
| `nav_hierarchy` | The Organization, Property and Profile navigation, sections and entries | `site_id`, Property id | When it is built for the current scope |
| `nav_header` | The header's links | — | When the header is drawn |
| `nav_user_menu` | The user menu's entries | — | When the header is drawn |
| `nav_help_menu` | The help menu's entries | — | When the header is drawn |
| `nav_site_control` | The add and manage links of the Property chooser | `organization`, `properties` or `property`, and the Property id | When the chooser is drawn |

For the last four, an entry is an array with `href` and `label`, and optionally `capability`: an entry with one is shown only to a user who has it. The check runs after the filter, on a module's entries as on OWA's.

### System health

| Filter | Value | Context | Runs |
|---|---|---|---|
| `system_health_sections` | The modules' sections so far, by key, each from `SystemHealth::section()` | — | When the **System health** screen is drawn, after Base's sections. A key Base uses is not taken. See [[Writing a Module\|v2-Writing-a-Module#adding-a-system-health-section]] |

### Users and access

| Filter | Value | Context | Runs |
|---|---|---|---|
| `auth_status` | Whether the request authenticated: `true` or `false` | — | After OWA has tried the credentials the request carries. A module can authenticate a request OWA did not |
| `allowed_sites_list` | The user's `owa_site_user` rows | — | When the Profiles a user is granted are loaded |

### Inside Base

| Filter | Runs |
|---|---|
| `tracking_properties_regular`, `tracking_properties_derived` | While Base is constructed, on the tracking property registry. They have run before any module's `registerFilters()`: a module adds its own properties with `registerTrackingProperties()` instead (see [[Event Handlers\|v2-Event-Handlers#new-tracking-event-types]]) |

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| `os` called with the operating system and the user agent | Called with the value and the event, as every property filter is |
| `HTTP_REFERER`, `HTTP_USER_AGENT`, `ip_address`, `os`, `browser_type`, `target_url`, `host` | Still filters, as properties of the registry. What `host` holds changed: see [[Event Properties\|v2-Event-Properties]] |
| `HTTP_HOST`, `full_host`, `browser`, `user_name`, `user_email`, `page_url` | Not properties in 2.0, so not filters. 2.0 does not look up the visitor's host name. The page's URL is `page_location` |
| `post_processed_tracking_event` | Unchanged. The `ingest.*` filters are new: use one when a change depends on the stage |
| `tracker_tag_cmds`, to add tracker commands to the tag | Still run when the Tracking Tag screen prints the tag. A Profile's bundle is changed with `tracker_bundle_config` |
