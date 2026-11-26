> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Entities]].

An entity is a class that declares one database table and holds one row of it. It extends `\OWA\Core\Entity`. The same object creates the table, reads a row into itself, and writes it back.

Reports do not read through entities: they read the reporting cube through the result set layer (see [[Declaring Metrics|v2-Declaring-Metrics]]). Entities are for the tables a module reads and writes row by row: settings, Profiles, users, goal event definitions, and a module's own tables.

## Names

| | Example |
|---|---|
| Entity name, used with `entityFactory()` | `acme.signup` |
| Class | `OWA\Module\Acme\Entity\Signup`, in `modules/Acme/Entity/Signup.php` |
| Table | `owa_acme_signup` |

The class is found by convention: the part after the dot, snake_case to PascalCase, under the module's `Entity` namespace. `base.custom_report` is `OWA\Module\Base\Entity\CustomReport`. A name with no class throws an exception naming the class it looked for. Module layout is on [[Writing a Module|v2-Writing-a-Module]].

The table prefix is always `owa_` (`Entity::TABLE_PREFIX`). It is not the `ns` setting.

## Declaring an entity

The constructor names the table and declares each column as a `DbColumn`, with a type from the `OWA_DTD_*` constants (see [[Database Access|v2-Database-Access#column-types]]).

```php
<?php
namespace OWA\Module\Acme\Entity;

class Signup extends \OWA\Core\Entity {

    public function __construct() {

        $this->setTableName( 'acme_signup' );

        $id = new \OWA\Module\Base\Classes\DbColumn( 'id', OWA_DTD_BIGINT );
        $id->setPrimaryKey();
        $this->setProperty( $id );

        $this->setProperty( new \OWA\Module\Base\Classes\DbColumn( 'site_id', OWA_DTD_VARCHAR64 ) );
        $this->setProperty( new \OWA\Module\Base\Classes\DbColumn( 'yyyymmdd', OWA_DTD_INT ) );
        $this->setProperty( new \OWA\Module\Base\Classes\DbColumn( 'seats', OWA_DTD_INT ) );

        $plan = new \OWA\Module\Base\Classes\DbColumn( 'plan', OWA_DTD_VARCHAR64 );
        $plan->setNullable();
        $this->setProperty( $plan );

        $this->addCompositeIndex( 'site_day', [ 'site_id', 'yyyymmdd' ] );
    }
}
```

The module lists it, and activating the module creates the table:

```php
public function _registerEntities() {

    $this->registerEntity( 'signup' );
}
```

A table added after the module's first release is created by a schema update, not by activation. See [[Schema Updater|v2-Schema-Updater]].

### Column options

Called on the `DbColumn` before `setProperty()`:

| Method | Effect |
|---|---|
| `setPrimaryKey()` | The column is the primary key |
| `setAutoIncrement()` | The database assigns the value. `create()` leaves the column out of the `INSERT` |
| `setIndex()` | A single-column index |
| `setNotNull()` | `NOT NULL` |
| `setDefaultValue( $n )` | A column default. Numbers only: a string default is not written |
| `setNullable()` | An unset value is written as `NULL` rather than `''` or `0`. For new columns: on a column that already holds `''`, absence would then be stored two ways |
| `setTruncatable( false )` | An over-long string is not cut to the column's width. By default it is, in characters, so the row is not refused under strict SQL mode |

A table is created in `utf8`, MySQL's three-byte encoding, unless the entity names another with `setCharacterEncoding()`. In a `utf8` table, characters above U+FFFF are removed from a value before it is stored.

### Table options

Called on the entity:

| Method | Effect |
|---|---|
| `addCompositeIndex( $name, $columns )` | An index over several columns, in key order. Named, so an update can drop it by name |
| `addUniqueIndex( $name, $columns )` | A `UNIQUE` index |
| `setCompositePrimaryKey( $columns )` | A primary key over several columns. No column may also call `setPrimaryKey()`. Not for a partitioned table |
| `setPartitionColumn( $column )` | Partition the table by range on a `yyyymmdd` column. The primary key becomes the key column plus this one, and the table is created with partitions for the current month and a year ahead |
| `setCharacterEncoding( $encoding )` | The table's character set, where it differs from the installation's |
| `setCachable()` | A row looked up by a column is kept for the rest of the request. There is no cache beyond the request |

A partitioned table of an active module is maintained by the `rotate-partitions` job with OWA's own: kept partitioned ahead, and old partitions dropped by `raw_retention_months`. See [[Scheduled Jobs|v2-Scheduled-Jobs]].

## Loading a row

```php
$signup = \OWA\Core\CoreAPI::entityFactory( 'acme.signup' );
$signup->load( $id );

if ( $signup->wasPersisted() ) {
    $plan = $signup->get( 'plan' );
}
```

| Method | |
|---|---|
| `load( $value, $col = 'id', $constraints = [] )` | Reads the first row where `$col` equals `$value` into the entity |
| `getByColumn( $col, $value, $constraints = [] )` | The same, arguments the other way round |
| `wasPersisted()` | `true` once a row was read, or `hydrate()` was called. `null` when no row matched |
| `hydrate( $row )` | Fills the entity from a row already fetched, as `load()` would |

`load()` throws an exception when `$value` is empty, including `0` and `'0'`.

`$constraints` narrows the lookup without changing which row is asked for, so a partitioned table can be pruned. A lookup by id names no date. If nothing is found with the constraints, the lookup is repeated without them:

```php
$chunk->load( $id, 'id', \OWA\Core\Db::factDateConstraint( $yyyymmdd ) );
```

## Reading and setting values

`get( $name )` returns a column's value, and `null` for a column the entity does not declare. `set( $name, $value )` changes it. Both ignore names that are not columns.

`setProperties( $array )` sets every key of the array that is a column, and skips the rest. It does not run `SetFilter` methods, and does not mark columns as changed (see [Saving](#saving)). A whitespace-only string is treated as no value.

An entity may define `<column>GetFilter( $value )` and `<column>SetFilter( $value )` methods. `get()` and `set()` pass the value through them. `get( $name, false )` and `set( $name, $value, false )` skip them.

`getProperties()` returns every column's value. `getPublicProperties()` leaves out the columns the entity lists in `$private_properties`, and is what REST responses are built from. `base.user` keeps `password`, `temp_passkey` and `session_epoch` out this way.

## Falsy values

`set()` does not store every falsy value. What it keeps depends on the column's declared type:

| Value | Numeric column (`OWA_DTD_INT`, `BIGINT`, `BOOLEAN`, …) | Text column |
|---|---|---|
| `null` | Ignored | Ignored |
| `''` | Ignored | Ignored |
| `0`, `0.0`, `false` | Stored | Ignored |
| `'0'` | Stored | Stored |

An ignored value leaves the column as it was. Handlers rely on this: `set( 'medium', $maybeEmpty )` keeps the existing value when there is none to replace it. `set()` cannot store `NULL`.

`set()` marks a column as changed when the new value differs from the old one by PHP's loose comparison (`!=`), or when one of the two is `NULL` and the other is not. `0` set over `NULL` is a change; `'1'` over `1` is not.

## Clearing a value

To empty a column on purpose, such as a description field the user cleared on an edit form, use `clear()`:

```php
$entity->clear( 'description' );
$entity->update();
```

`clear()` stores the column's empty value and marks it changed, so `update()` writes it. The empty value is what `create()` writes for a column never set: `NULL` on a nullable column, `0` on a numeric one, `''` on a text one.

## Saving

| Method | Writes |
|---|---|
| `create()` | An `INSERT` of every column. A column never set is written as `0` for a numeric type and `''` for a text type, or `NULL` if the column is nullable |
| `update( $where = '' )` | An `UPDATE` of the row whose `id` (or the column named by `$where`) matches the entity's value. Columns holding a truthy value are written, and columns changed by `set()` or `clear()` since the last write |
| `save()` | `update()` if the row was loaded, otherwise `create()` |
| `delete( $value = '', $col = 'id' )` | A `DELETE` of the rows where `$col` equals `$value`, or the entity's own id |

Each returns `true` on success and `false` when the database refused the statement.

`delete()` with no value and no id is refused rather than run: it would have no `WHERE` clause. The error log says `Refusing to delete from <table>: no <column> given, from <file>:<line>.` The database layer refuses an unfiltered `UPDATE` or `DELETE` too: see [[Database Access|v2-Database-Access#where-drops-empty-values]].

## Entities worth knowing

Not every entity: the ones a module or an integration is most likely to read.

| Entity | Table | Holds |
|---|---|---|
| `base.organization` | `owa_organization` | The Organization. An installation has one |
| `base.property` | `owa_property` | A Property: the website or app being measured |
| `base.site` | `owa_site` | An Observation Profile, the thing a tracking tag names by `site_id`. `\OWA\Module\Base\Entity\Site::forSiteId( $site_id )` loads one |
| `base.site_user` | `owa_site_user` | Which users may see which Profile. A user granted any Profile of a Property sees the Property |
| `base.user` | `owa_user` | A user account |
| `base.setting` | `owa_setting` | One setting at one scope. Read settings with `\OWA\Core\CoreAPI::getSetting()`, not this entity. See [[Settings\|v2-Settings]] |
| `base.goal_event_definition` | `owa_goal_event_definition` | One goal event definition of a Property |
| `base.goal_event_definition_condition` | `owa_goal_event_definition_condition` | One condition of a goal event definition |
| `base.custom_dimension` | `owa_custom_dimension` | One registered custom dimension. See [[Custom Dimensions\|v2-Custom-Dimensions]] |
| `base.custom_report` | `owa_custom_report` | A custom report, a funnel, or a user's own version of a shipped report, of one Property |
| `base.event_raw` | `owa_event_raw` | Every tracked event. See [[Data Model\|v2-Data-Model]] |
| `base.visitor_acquisition` | `owa_visitor_acquisition` | One row per visitor |
| `base.event` | none | The shape of a reporting cube. Each Property's cube is its own table, `owa_event_<property id>`; `\OWA\Module\Base\Classes\Cube\Cubes::entityFor( $property_id )` binds the shape to one |

Every table OWA creates is listed on [[Data Model|v2-Data-Model#other-tables]].

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| The fact and dimension entities: `base.request`, `base.session`, `base.click`, `base.action_fact`, `base.commerce_transaction_fact`, `base.document`, `base.visitor`, `base.ua`, `base.os`, `base.host`, `base.referer` and the rest | Gone. Event data is in `base.event_raw`, and reports read the cubes |
| `base.domstream` | `domstream.domstream_chunk` and `domstream.domstream_payload`, in the Domstream module |
| `base.goal_event`, `base.goal_event_condition` | `base.goal_event_definition`, `base.goal_event_definition_condition` |
| `base.queue_item` | Gone, with the event queue |
| An `owa_<name>` class, from a file the factory required by name | PSR-4 classes only |
| Rows cached across requests by the File Cache or Memcached module | A row is kept for the rest of the request only |
