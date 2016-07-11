# WithSymbolStorage

The `WithSymbolStorage` trait realizes simple storage of scalar values. Object references either in the `$abstract` or the `$value` used are prohibited. In other words, it is not to be used as a Service Locator.

## Features

Once `use`ed in a class, the trait publishes the following methods:

|Method|Use|
|------|---|
|`storeValue($abstract,$value)`| where $abstract is a string and value is either scalar or a callable.|
|`retrieveValue($abstract, $default)`| where $abstract is a string identifier and $default is returned if not found.|
|`enableSymbols()`| enables storeValue() and RetrieveValue(). |
|`disableSymbols()`| (symbols are disabled by default.) disables storeValue() and RetrieveValue(). Throws an exception if either are called.|

## Side Effects

Internally, `WithSymbolStorage` accepts a callable in addition to scalars. This would normally open its use as a class factory or service locator. To discourage this use, the `$value` is tested for classes and fails if an attempt is made to store them. Additionally, the callable **is executed once** before storing the value. The purpose for this is to evaluate the callable return, which must not result in either a string or object representation of a class.

One side effect of resolving a callable to validate its return type is that any callable must be executed at least once before it is usable. For example:

```php
// store a callable that maintains a counter
$thing->storeValue('counter', function () { static $counter = 1; return $counter++; });
```

Everything seems fine until you use it the first time expecting ` 1 ` is the first return value.

```php
var_dump($thing->retrieveValue('counter'));
// returns...
int(2)
```

The reason for this is that `storeValue()` ran the callable once to validate its return value.

> Note: Anonymous classes have not been fully tested.

## Example

### Valid uses
```php
class Things {
    use WithSymbolStorage;
}

$things = new Things;
// enable the symbol table
$things->enableSymbols();

// store a scalar - this is valid
$things->storeValue(
    'db.connection',
    [
        'dsn'=>'mysql:dbname=test;host=127.0.0.1', 
        'username'=>'test', 
        'passwd'=>'password'
    ]);

// store a callable with a non-class result
$things->storeValue(
    'time', 
    function ($<host_class_instance>) { 
        return Carbon\Carbon::now()->toDayDateTimeString(); 
    })
```
### Invalid uses
```php
// invalid - $abstract is a class
// throws an exception
$things->storeValue(MyClass::class, ['connection' => 'sad-feet'));

// invalid - $value returns a class
// throws an exception
$things->storeValue(
    'view', 
    function ($host_class) { 
        return new View($host_class->getViewPaths()); 
    });

// also throws an exception
$things->storeValue(
    'view', 
    function ($host_class) { 
        return View::class; 
    });
```

## Caveats

There are ways around everything it seems. The purpose of this trait is to provide configuration information local to a class, and not to be used as a service locator or object factory. Don't do it.

