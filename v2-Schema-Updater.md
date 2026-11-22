> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Schema Updater|Schema-Updater]].

A schema update changes a module's tables, or the data in them, from one schema version to the next. Each module numbers its own versions. OWA records the version each module is at in its `schema_version` setting, and applies the updates between that and the version the module's code requires.

Running updates on an installation is on [[Upgrading from 1.x|Upgrading-from-1.x]] and [[Command Line Interface|v2-Command-Line-Interface#core-update-schema]]. This page is for writing one.

## The schema version a module requires

The module's constructor sets it, before calling `parent::__construct()`:

```php
$this->required_schema_version = 2;
```

| | |
|---|---|
| Activating the module | Creates its tables from their entities. If every table was created new, records `required_schema_version`: a new table already has every column a later update would add |
| Recorded version below `required_schema_version` | Updates are pending for the module |
| No recorded version | Read as 1 |

A module with no tables leaves the version at 1. A module whose tables existed when it was activated, with no recorded version, has the version left unset and gets the notice `Module <name> has tables but no recorded schema version, so its version was left unset rather than assumed current. Run "cmd=core-update-schema" to apply any pending updates and record it.`

Base's version also covers the tracker: Base is up to date only when its `tracker_build` setting matches the hash of the tracker this release built. A release that changes the tracker therefore asks for an update even when the schema has not changed, and that update publishes the Profiles' tracking bundles. See [[Tracking Tag|v2-Tracking-Tag]].

## The update class

An update is a class in the module's `Update/` directory, named `UpdateNNN` in `UpdateNNN.php`, where `NNN` is the schema version it brings the module to. It extends `\OWA\Core\Update`.

```php
<?php
namespace OWA\Module\Acme\Update;

/**
 * owa_acme_signup.
 */
class Update002 extends \OWA\Core\Update {

    public $schema_version = 2;

    public function up( $force = false ) {

        $entity = \OWA\Core\CoreAPI::entityFactory( 'acme.signup' );

        if ( \OWA\Core\CoreAPI::dbSingleton()->tableExists( $entity->getTableName() ) ) {

            return true;
        }

        if ( $entity->createTable() === false ) {

            $this->e->notice( sprintf( 'Create table %s failed', $entity->getTableName() ) );

            return false;
        }

        return true;
    }

    public function down() {

        $entity = \OWA\Core\CoreAPI::entityFactory( 'acme.signup' );

        if ( ! \OWA\Core\CoreAPI::dbSingleton()->tableExists( $entity->getTableName() ) ) {

            return true;
        }

        if ( $entity->dropTable() === false ) {

            $this->e->notice( sprintf( 'Drop table %s failed', $entity->getTableName() ) );

            return false;
        }

        return true;
    }
}
```

The file name, class name and namespace must agree: a class Composer cannot autoload is never found. The version is taken from the digits of the file name. `cmd=core-update-schema apply=acme.2` looks for `Update002`, so pad the number to three digits.

| Member | |
|---|---|
| `up( $force = false )` | Makes the change. Returns `true` on success |
| `down()` | Undoes it. Returns `true` on success |
| `pre()`, `post()` | Run before and after `up()`. Both default to `true` |
| `$is_cli_mode_required` | `true` for an update too long for a web request. From the update screen, the module's updates stop before any is applied, and the log says `Aborting update <n>. This update must be applied using the command line interface.` |
| `$down_does_not_restore` | For an update whose `up()` deletes or merges data: what `down()` cannot put back, in a sentence. Logged before a rollback starts |
| `$awaiting` | Set by `up()`, with `false` returned, when the update needs something from the operator first, such as a choice. The run stops as waiting rather than failed, and the update says what to do in its own notice |
| `$this->e->notice()` | A message for the operator: written to the log, and printed by `cmd=core-update-schema` |

## How updates are applied

1. `cmd=core-update-schema`, or **Apply updates** on the update screen, takes each module with pending updates.
2. For each, it applies `UpdateNNN` for every `NNN` above the recorded version and up to `required_schema_version`, lowest first.
3. Each update runs `pre()`, `up()`, `post()`. When all three return `true`, the module's `schema_version` is set to `NNN`.
4. The first update to fail or wait stops the run. The recorded version is that of the last update that succeeded, so the next run starts with the one that failed.

An update applies only to the version one below it. Applied on its own (`apply=acme.3`) to a module at any other version, it refuses, unless `--force` is given.

While a schema update is pending:

| | |
|---|---|
| Admin screens | Redirect to the update screen |
| Command line commands other than `core-update-schema`, and the REST API | Refuse with `Cannot perform action. OWA Updates required.` |
| The scheduler | Runs no job: `Schema updates are pending, so no job can run. Apply them with cmd=core-update-schema.` |
| Tracking | Not checked. A beacon that needs a table the update has not created yet is lost: see [[Upgrading from 1.x\|Upgrading-from-1.x]] |

An update pending only for a new tracker build redirects the admin screens and stops nothing else.

## Writing an update

**`up()` must be idempotent.** An update can be re-run with `--force`, and more often finds its change already made: a table created by an earlier update is built from the current entity, so it already has every column later updates add. An installation that jumps several versions at once meets this every time.

**`down()` must be the exact inverse of `up()`**: every column, index and table `up()` added or removed, put back as it was. It must be idempotent too: a rollback that stopped part way has to be runnable again. Where `up()` deletes data that cannot be recovered, say what in `$down_does_not_restore`.

**A `down()` that restores a column cannot ask the entity for its definition**, because the entity stopped declaring the column when `up()` removed it. `getColumn()` throws `<class> does not declare a column called "<column>"`. Spell the type out in the update instead.

**Do not test `addColumn()`'s result for failure.** It returns `false` when the column is already there, as well as when it could not be added. An update that stops on that `false` never records its version, and every admin screen shows the update notice on a database that is already correct. Use `addColumnIfMissing()`. A test fails on an update that reads `addColumn()`'s `false` as failure.

**Keep a copy of what you delete.** An update that deletes or rewrites settings rows stores the rows first, in a setting of its own, so `down()` can put them back exactly. `SettingRows` does this.

**Write data with SQL, not entities.** An entity describes the table as the current code has it, which is not necessarily the table at this update's version.

## Helpers

On `\OWA\Core\Update`:

| Method | |
|---|---|
| `addColumnIfMissing( $entity, $column, $definition = '' )` | Adds a column unless it is there. With `$definition`, for a column the entity no longer declares |
| `dropColumnIfPresent( $entity, $column )` | Drops a column if it is there |
| `tableFor( $key )` | The table for `'module.entity'`, or for a bare name under the `owa_` prefix |

Two traits in `OWA\Module\Base\Update`, for `use` in an update class:

| Trait | Method | |
|---|---|---|
| `CubeColumn` | `addRawColumn( $column )` | Adds a column to `owa_event_raw` and to every reporting cube. The cube has every raw column, so a column on raw alone fails the next cube build |
| | `addCubeColumn( $column )`, `addCubeColumns( $columns )` | Adds columns to every cube, rebuilding each cube once |
| | `dropCubeColumn( $column )`, `dropCubeColumns( $columns )` | The inverses |
| | `dropColumns( $columns )` | Drops columns from every cube, then from raw, by name |
| | `restoreColumn( $column, $type )` | Adds a column back to raw and every cube, empty, with an explicit `OWA_DTD_*` type |
| `SettingRows` | `record()`, `writeRecord()`, `deleteRecord()`, `restoreRow()` | Keeps install-scope `owa_setting` rows in a record setting so `down()` can restore them. The class defines `BEFORE`, the record's name, and `INSTALL_SCOPE_ID` |

A cube's column is added by rewriting every row (`ALTER TABLE … FORCE, ALGORITHM=INPLACE`), not instantly: a column added instantly leaves row-format metadata that makes the cube build's partition swap fail with error 1731. `CubeColumn` handles this, and rebuilds any cube left with instant columns.

## Rolling back

```bash
php cli.php cmd=core-update-schema rollback=acme.2
```

A rollback runs `down()` and sets the version to one below. It is refused unless the module is at that update's version, or the one before it after a failed `up()`. When `down()` fails part way, the recorded version is left where it was and the command says so: inspect the schema before applying or rolling back again.

## Commands

`php cli.php cmd=core-update-schema` applies every pending update. Its arguments:

<!-- BEGIN GENERATED: cli-core-update-schema -->

| Argument | Description |
|---|---|
| `--listpending` | List the modules with pending updates, and apply nothing. |
| `apply=<module>.<sequence>` | Apply one update. |
| `rollback=<module>.<sequence>` | Roll back one update. |
| `--force` | With apply=: apply out of sequence. |
| `since=<cutoff>` | For the 1.x history migration: migrate events newer than a date (yyyymmdd) or a period such as 2years. |
| `--all` | For the 1.x history migration: migrate everything. |

<!-- END GENERATED: cli-core-update-schema -->

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| Updates applied from the browser on the next admin request, or with `cmd=update` | The same, except that Base's Update062 (the 1.x history migration) and Update066 run from the command line only, so an upgrade from 1.x needs `cmd=core-update-schema` |
| Base updated from any schema | From 1.14 (schema 33) or later only. An older installation upgrades to 1.14 first |
| `Update/UpdateNNN.php` classes, and the older `updates/<NNN>.php` files | `Update/UpdateNNN.php` classes only |
| Base up to date when its schema was | Also when the built tracker is the one last published |
