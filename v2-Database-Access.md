> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Database Access|Database-Access]].

OWA reaches its database through `\OWA\Core\Db`: a connection, a query builder, and the DDL and partition operations the schema updates and scheduled jobs use. A driver class extends it for one database.

Most module code does not build SQL. Rows of a table are read and written through [[entities|v2-Entities]]; report data is read through metrics and dimensions ([[Declaring Metrics|v2-Declaring-Metrics]]).

## Database servers

<!-- BEGIN GENERATED: database-servers -->

| Server | Oldest supported |
|---|---|
| MySQL, and servers that report a MySQL version | 8.0.21 |
| MariaDB | 10.11 |

<!-- END GENERATED: database-servers -->

Why these versions, and the session SQL mode OWA sets on connect (`STRICT_ALL_TABLES` unless `OWA_DB_SQL_MODE` says otherwise), are on [[Technical Requirements|v2-Technical-Requirements#database-server]].

## Drivers

The `db_type` setting, or `OWA_DB_TYPE` in `owa-config.php`, picks the driver:

| `db_type` | Driver class | Transport |
|---|---|---|
| `mysql` (the default) | `OWA\Core\Db\PdoMysql` where the `pdo_mysql` extension is loaded, otherwise `OWA\Core\Db\Mysql` | PDO, or mysqli |
| `pdo_mysql`, `pdo` | `OWA\Core\Db\PdoMysql` | PDO |
| `mysqli` | `OWA\Core\Db\Mysql` | mysqli, built on mysqlnd |
| anything else, `<type>` | `owa_db_<type>` | The third-party driver's own |

Both bundled drivers bind values to `?` placeholders rather than escaping them into the statement, and return every value as a string or `NULL`.

### A third-party driver

A driver for another database is a class `owa_db_<type>` that extends `\OWA\Core\Db`, and that an autoloader can load, such as one declared in a module's `composer.json` `autoload` section. Set `db_type` to `<type>`. When OWA cannot load the class, it has no database connection, and the error log says `No database driver for <type>: no class owa_db_<type> is loadable.`

The driver supplies two things:

| | Methods or constants | The MySQL version |
|---|---|---|
| Transport | `connect()`, `close()`, `query( $sql, $params )`, `get_row()`, `get_results()`, `get_result_iterator()`, `prepare()`, `getAffectedRows()` | `OWA\Core\Db\Pdo` |
| Dialect | The `OWA_DTD_*` column types and `OWA_SQL_*` statement templates, defined when the driver loads, and the schema introspection: `tableExists()`, `indexExists()`, `listColumns()`, `supportsPartitioning()` and the partition queries | The `OWA\Core\Db\MysqlDialect` trait |

`prepare()` has no default: the base class throws a `RuntimeException` naming the driver. A dialect that cannot partition answers `false` from `supportsPartitioning()`, and tables are then created unpartitioned.

OWA no longer loads a driver from `plugins/db/owa_db_<type>.php`.

## The connection

```php
$db = \OWA\Core\CoreAPI::dbSingleton();
```

One object per request, holding one connection, opened on the first query. It builds **one statement at a time**: each query resets the builder, so finish one statement before starting the next.

`$db->lastQueryError()` is what the server said about the most recent statement it refused. It is not cleared by a later success, so read it straight after the call that returned `false`.

## SQL with placeholders

For a statement the builder cannot express, write the SQL and pass the values separately:

```php
$row = $db->get_row(
    'SELECT id, name FROM owa_site WHERE site_id = ?',
    [ $site_id ] );

$rows = $db->get_results(
    sprintf( 'SELECT site_id FROM owa_site WHERE id IN (%s)', \OWA\Core\Db::placeholders( count( $ids ) ) ),
    $ids );
```

| Method | Returns |
|---|---|
| `query( $sql, $params = [] )` | `true` for a statement with no result set, a result for one with, `false` when refused |
| `get_row( $sql, $params = [] )` | One row as `column => value`, or `null` |
| `get_results( $sql, $params = [] )` | A list of rows, or `null` when there are none or the query failed |
| `get_result_iterator( $sql, $params = [] )` | A generator yielding one row at a time, for a result too large to hold as arrays |
| `tableExists( $table )` | Whether the table is there |
| `Db::placeholders( $n )` | `?, ?, ?` for an `IN` list of `$n` values. Throws for fewer than one |

Values go in `$params`, in the order of the placeholders. A table or column name cannot be a placeholder: one that does not come from your own code must be checked before it is interpolated.

## The query builder

### SELECT

```php
$db->selectFrom( 'owa_acme_signup' );
$db->selectColumn( 'plan' );
$db->selectColumn( 'sum(seats)', 'seats' );
$db->where( 'site_id', $site_id );
$db->where( 'yyyymmdd', [ 'start' => 20261101, 'end' => 20261130 ], 'between' );
$db->groupBy( 'plan' );
$db->orderBy( 'seats', OWA_SQL_DESCENDING );
$db->limit( 10 );

$rows = $db->getAllRows();
```

| Method | |
|---|---|
| `selectFrom( $table, $as = '' )` | The table. Call again for a second one |
| `selectColumn( $expression, $as = '' )` | A column or expression, and its alias |
| `where( $column, $value, $operator = '=' )` | A condition. Conditions are joined with `AND` |
| `whereSql( $key, $sql, $bindings = [] )` | A condition written as SQL, with its own `?` placeholders. The SQL must be your own, never a request's |
| `groupBy( $column )` | |
| `having( $expression, $value, $operator = '=' )` | As `where()`, for an aggregate |
| `orderBy( $column, $direction = '' )` | `OWA_SQL_ASCENDING` or `OWA_SQL_DESCENDING`. Anything else is the default direction |
| `limit( $n )`, `offset( $n )` | |
| `getAllRows()` | Every row, or `null` |
| `getOneRow()` | The first row, or `null`. Adds `LIMIT 1` |

### INSERT, UPDATE, DELETE

```php
$db->insertInto( 'owa_acme_signup' );
$db->set( 'id', $id );
$db->set( 'plan', 'team' );
$db->executeQuery();

$db->updateTable( 'owa_acme_signup' );
$db->set( 'plan', 'business' );
$db->where( 'id', $id );
$db->executeQuery();

$db->deleteFrom( 'owa_acme_signup' );
$db->where( 'id', $id );
$db->executeQuery();
```

`executeQuery()` returns `true` on success and `false` when the statement was refused.

## Conditions

`where()` binds the value. The column, or the expression in its place, is written into the statement as given, so it must come from your own code.

| Operator | Matches |
|---|---|
| `=`, `==` | Equal |
| `!=` | Not equal, or no value |
| `>`, `>=`, `<`, `<=` | |
| `between` | `$value` is `[ 'start' => …, 'end' => … ]`, both included |
| `in` | `$value` is a list. An empty list matches nothing |
| `=~`, `!~` | Matches, or does not match, a regular expression. `!~` also matches no value |
| `=@`, `!@` | Contains, or does not contain, a string. `!@` also matches no value |
| `empty` | `NULL` or `''`. The value is ignored, but must not be empty (see below) |
| `notempty` | Neither `NULL` nor `''` |

Any other operator is dropped from the statement, and the debug log says `Refusing constraint with disallowed operator: <operator>`.

The negating operators (`!=`, `!~`, `!@`) also match rows where the column is `NULL`, in `WHERE` only: `NULL != 'organic'` is not true in SQL, and without this a filter would drop every row with no value.

A second `where()` on the same column replaces the first. To apply two conditions to one column, give each a key as the fourth argument: `where( 'yyyymmdd', $from, '>=', 'from' )`.

### `where()` drops empty values

`where()` ignores a condition whose value is empty: `''`, `null`, `false` or an empty array. `0` and `'0'` are values and are kept. To match an empty string, pass `' '` (one space).

An `UPDATE` or `DELETE` whose conditions were all dropped would touch every row, so the builder refuses to run one with no `WHERE` clause. It returns `false`, resets the builder, and the error log says:

```
Refusing DELETE on owa_acme_signup with no WHERE clause, from modules/Acme/Classes/Signups.php:42.
```

Check the value before building the statement when an empty one means something to the caller.

## Transactions

```php
$db->beginTransaction();

if ( $a->create() !== true || $b->create() !== true ) {
    $db->rollbackTransaction();
    return false;
}

$db->endTransaction();
```

`endTransaction()` commits.

## Creating and changing tables

Tables are created from their entities. `$entity->createTable()` runs `CREATE TABLE IF NOT EXISTS` with the entity's columns, indexes, primary key and partitions. Activating a module creates the tables of the entities it registers; a schema update creates any added later. See [[Entities|v2-Entities#declaring-an-entity]] and [[Schema Updater|v2-Schema-Updater]].

Changes to an existing table, through the entity, which supplies each column's definition:

| Method | |
|---|---|
| `$entity->addColumn( $column )` | Adds a declared column, then its index if it declares one. Returns `false` when the column is already there, as well as on failure |
| `$entity->dropColumn( $column )` | |
| `$entity->modifyColumn( $column )` | Changes a column to its current declaration |
| `$entity->renameColumn( $old, $new )` | |
| `$entity->renameTable( $new_name )` | |
| `$entity->dropTable()` | `DROP TABLE IF EXISTS` |

And on `$db`, by table name:

| Method | |
|---|---|
| `addIndex( $table, 'col_a, col_b' )` | An index named `idx_<columns>`. Does nothing when an index over the same columns exists |
| `dropIndex( $table, $index_name )` | Takes the index's name, not its columns |
| `addColumn( $table, $column, $definition )` | For a column no entity declares any more, such as one a `down()` restores |
| `addColumnRebuilding()`, `alterColumnsRebuilding()`, `rebuildTable()` | Column changes that rewrite every row. A reporting cube needs these: see [[Schema Updater\|v2-Schema-Updater#helpers]] |

The partition operations (`partitionTable()`, `dropPartition()`, `reorganizePartitions()`, `exchangePartition()` and the rest) are used by the `rotate-partitions` job and the cube build. A module's partitioned table is maintained by that job: see [[Entities|v2-Entities#table-options]].

## Column types

The driver's dialect defines the types a column is declared with. The MySQL values:

| Constant | MySQL | Treated as |
|---|---|---|
| `OWA_DTD_BIGINT` | `BIGINT` | numeric |
| `OWA_DTD_INT` | `INT` | numeric |
| `OWA_DTD_SMALLINT` | `SMALLINT` | numeric |
| `OWA_DTD_TINYINT` | `TINYINT(1)` | numeric |
| `OWA_DTD_TINYINT2` | `TINYINT(2)` | numeric |
| `OWA_DTD_TINYINT4` | `TINYINT(4)` | numeric |
| `OWA_DTD_BOOLEAN` | `TINYINT(1)` | numeric |
| `OWA_DTD_SERIAL` | `SERIAL` | numeric |
| `OWA_DTD_DECIMAL6_1` | `DECIMAL(6,1)` | numeric |
| `OWA_DTD_VARCHAR10`, `16`, `24`, `32`, `45`, `64`, `128`, `255`, `512`, `1024` | `VARCHAR(n)` | text |
| `OWA_DTD_CHAR2`, `OWA_DTD_CHAR3` | `CHAR(2)`, `CHAR(3)` | text |
| `OWA_DTD_TEXT` | `MEDIUMTEXT` | text |
| `OWA_DTD_JSON` | `JSON` | text |
| `OWA_DTD_BLOB` | `BLOB` | text |
| `OWA_DTD_TIMESTAMP` | `TIMESTAMP` | neither |

Whether a type is numeric or text decides which falsy values an entity stores and what it writes for an unset column: see [[Entities|v2-Entities#falsy-values]]. Compare a column's type against these constants, never against the MySQL spelling: another dialect spells them differently.

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| `owa_db` and `owa_db_mysql`, kept by the compatibility aliases | `\OWA\Core\Db` and `\OWA\Core\Db\Mysql`. The old names do not resolve |
| A third-party driver required from `plugins/db/owa_db_<type>.php` | An autoloaded `owa_db_<type>` class. `plugins/` is not read |
| MySQL 5.7 or later | MySQL 8.0.21 or later, or MariaDB 10.11 or later |
