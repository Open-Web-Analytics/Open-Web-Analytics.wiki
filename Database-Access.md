OWA provides access to the database through the use of `owa_db` — a specialized database access layer that implements platform-specific database connection and SQL query construction. Use of `owa_db` ensures that your database queries will execute properly no matter what database platform is in use (MySQL, PostgreSQL, etc.).

## Database Access Object

All access to the database is done via OWA's data access object (DAO). You can fetch the DAO via coreAPI by calling the `dbSingleton` method.

```php
$db = owa_coreAPI::dbSingleton();
```

## Constructing SQL Queries

`owa_db` provides developers with a facility to construct platform-independent SQL queries that will execute properly across all database platforms that OWA supports. `owa_db` implements many methods that should be used to construct the various parts of a SQL query.

### SELECT

To construct a select query, begin by specifying the table to select from:

```php
$db->selectFrom('name_of_table');
```

Then specify the columns that you wish to select using the `selectColumn` method. For example:

```php
$db->selectColumn('col');
$db->selectColumn('col2');
$db->selectColumn('count (col3)');
$db->selectColumn('sum (col4) as column_4');
```

#### WHERE

Then construct your `WHERE` clause by adding constraints using the `where` method. The `where` method takes a column name, a value, and an alternative operator (the default is `=`):

```php
$db->where('column_name', 'value');
$db->where('column_name', 'value', '!=');
```

You can also set multiple constraints at once by passing `multiWhere` an array of constraints. For example:

```php
$constraints = array();
$constraints['my_constraint'] = array('col2', 'value');
$constraints['my_constraint'] = array('col3', 'value', '!=');
$db->multiWhere($constraints);
```

#### GROUP BY

GROUP BY clauses can be added using the `groupBy` method:

```php
$db->groupBy('column_name');
```

#### ORDER BY

ORDER BY clauses can be added using the `orderBy` method:

```php
$db->orderBy('column_name');
```

#### ORDER

ORDER clauses can be added using the `order` method. Two constants implement the ascending (`OWA_SQL_ASCENDING`) and descending (`OWA_SQL_DESCENDING`) values.

```php
$db->order(OWA_SQL_DESCENDING);
```

#### LIMIT

LIMIT clauses can be added using the `limit` method. The `limit` method takes a numeric value that represents the number of rows you want to limit the query to returning.

```php
$db->limit(10);
```

#### OFFSET

OFFSET clauses can be added using the `offset` method. The `offset` method takes a numeric value that represents the offset to limit the query to returning.

```php
$db->offset(10);
```

#### Executing the Query

`owa_db` implements two execution methods for SELECT queries.

The `getAllRows` method should be used when the query is known to return multiple rows of data:

```php
$db->getAllRows();
```

The `getOneRow` method should be used when the query is known to return a single row:

```php
$db->getOneRow();
```

### INSERT

To construct an INSERT query, first specify the table into which data will be inserted by using the `insertInto` method:

```php
$db->insertInto('table_name');
```

#### Specifying Values

Next, specify the name of the column and the value that you wish to insert using the `set` method:

```php
$db->set('name', 'value');
```

#### Executing the Query

Once the query is constructed, use the `executeQuery` method to execute it:

```php
$ret = $db->executeQuery();

if ($ret == true) {
     $this->debug('Query executed successfully');
} else {
     $this->debug('Query did not execute successfully');
}
```

### UPDATE

To construct an UPDATE query, first specify the table in which data will be updated by using the `updateTable` method:

```php
$db->updateTable('table_name');
```

#### Specifying the Values to Update

Next, specify the name of the column and the value that you wish to update using the `set` method:

```php
$db->set('name', 'value');
```

#### Executing the Query

Once the query is constructed, use the `executeQuery` method to execute it:

```php
$ret = $db->executeQuery();

if ($ret == true) {
     $this->debug('Query executed successfully');
} else {
     $this->debug('Query did not execute successfully');
}
```

### Table Creation

### Table Modification
