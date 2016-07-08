# NineBase and QueryBuilder

NineBase is the framework PDO wrapper. [QueryBuilder](https://www.opulencephp.com/docs/1.0/database-query-builders) is a fluent SQL builder.

## Table of Contents
1. [Components](#components)
1. [Using NineBase](#using-ninebase)
1. [Using execute() with QueryBuilder](#using-execute-with-querybuilder)
  * [Executing Fluently](#executing-fluently)
  * [Standard Queries](#standard-queries)
1. [Notes](#notes)
  * [Query Methods](#query-methods)
  * [Management Methods](#management-methods)
  

<h2 id="components">Components</h2>

NineBase wraps PDO, and embeds `Connections` for connection management, and `QueryBuilder` for fluently writing SQL queries.

* `NineBase` - the `PDO` wrapper.
* [`ExtendedPdo`](https://github.com/auraphp/Aura.Sql) PDO extension.
* `Connections` - the database connection manager.
* `QueryBuilder` - the [Opulence QueryBuilder](https://github.com/opulencephp/querybuilders) with an added new `GenericQueryBuilder` for convenience.

<h3 id="using-ninebase">Using NineBase</h3>

Example configuration:

```php
return [
    // fetch mode used by the PDO layer. Probably should not change,
    // but have at it.
    'fetch'            => PDO::FETCH_CLASS,
    'fetchClass'       => stdClass::class,
    'persistent'       => FALSE,

    // connection sets available to the application.
    'connections'      => [
        'test' => [
            'driver'   => 'sqlite',
            'database' => database_path() . '/database.sqlite',
            'prefix'   => '',
        ],
        'default' => [
            'driver'    => 'mysql',
            'host'      => env('DB_HOST', 'localhost'),
            'database'  => env('DB_DATABASE', 'database'),
            'username'  => env('DB_USERNAME', 'username'),
            'password'  => env('DB_PASSWORD', ''),
            'charset'   => 'utf8',
            'collation' => 'utf8_unicode_ci',
            'prefix'    => '',
            'strict'    => FALSE,
            'logging'   => env('DEBUG') === TRUE,
        ],
        [...]
    ]

];
```

<h4 id="using-execute">Using `execute()` with QueryBuilder</h4>

```php
namespace Nine\Database;

// create the database with connections
$db = new NineBase(new Connections(config('database')));

// connect to the default connection
$db->connect('default');

// query
$query = $db->execute($db->query->select('*')->from('users')->where('id = 1'));

// the result will be a Nine\Collections\Collection containing the result.
// result can be treated as an array; ie - $result[0] is the first record.
$result = $db->collect();
``` 

<h4 id="executing-fluently">Executing Fluently</h4>

```php
$db->connect('default')
   ->execute($db->query->select('*')->from('users')->where('id = 1'))
   ->collect();
```

<h4 id="standard-queries">Standard Queries</h4>

```php
// the result will be the first returned record.
$first = $db->connect('default')->query('select * from users where id = 1');

// you can then use collect() to return the remaining results as a Collection
$remainder = $db->collect();

// or - use the result PDOStatement to do whatever you like:
$statement = $db->getStatement();

// ie:
while ($next = $statement->fetch()) {
    ...
}

// etc.
```

<h3 id="notes">Notes:</h3>

> Where `$sql|Query` can be either an SQL string or the result of `query->build()` and the binding `parameters` array is optional.

<h4 id="query-methods">Query Methods</h4>

|Method|Description|
|------|-----------|
|`collect()` |returns a collection of the result(s)|
|`execute($sql|query[,parameters])|` |runs the query and returns the NineBase instance that ran it. (fluent)|
|`query($sql|Query[,parameters])` |runs the passed SQL string or query->build() result and returns the first fetched result.|
|`query->build()` |begins an SQL builder session and returns an `instanceof` `Query` (Opulence).|
|`queryAll($sql|Query[,parameters])` |returns a `Collection` of one or more records.|
|`queryFirst($sql|Query[,parameters])` |limits the query to 1 record and returns the result.|

<h4 id="management-methods">Management Methods</h4>

|Method|Description|
|------|-----------|
|`connect(<connection_name>)` |establishes a connection and returns the NineBase instance. (fluent)|
|`disconnect()` |disconnects all connections.|
|`getConnection()` |returns the connected Pdo|Aura\ExtendedPdo object.|
|`getConnectionName()` |returns the string name of the connection. (ie: 'default')|
|`getConnections()` |returns the embedded `Connections` object.|
|`getSql()` |returns the last SQL string or `Query` object created or executed.|
|`getStatement()` |returns the PDOStatement of the last query.|
