OWA utilizes an object relational mapping ayer (ORM) in order to provide an abstraction between data objects and how they are stored/persisted. Entities are specialized objects in the OWA framework that represent distinct rows of data stored in OWA's database tables.

Entity objects provide developers with a set of consistent methods that can be used to create, retrieve, update, and delete data from the database. Entity objects also are used to specify the data schema used by the underlying storage layer (i.e. MySql, etc.).

## Working with Entities

Entities live under the ``entities`` folder within the module that they are a part of.

To work with an entity, use the core API's ''entityFactory'' method to create a new entity object of the type you want using the module.name notation.  

```php
$entity = owa_core API::entityFactory('module.name'); 
```

Once you have created the entity object you can call is various methods to manipulate it.

## Loading Data

One of the most frequent entity operations is to retrieve an entities data from the database.

Once you have created the type of entity you want to work with, simply call its load function to populate the entity with data from the database.

The `load` method assumes that you are passing it the id of the entity to load:

```php
$entity->load(1234);
```

## Accessing Entity Properties

Once you have loaded an entiy you can access its properties by calling the 
`get` method.

Entity properties correspond to the name of the columns in the database 
table that the entity stores its data into. Simply pass the `get` method 
the name of the property you want to retrieve:

```php
$value = $entity->get('name');
```

Alternately you can change an entity's property by setting a new using the 
`set` method:

```php 
$entity->set('name', 'value');
```

## Saving Entity to the Database

Once an entity's properties are set it can be persisted to the database using eitehr the `create` or `update` methods.
