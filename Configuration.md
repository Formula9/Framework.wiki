## Configuration

Configuration is handled by the `Config` class in Formula Nine. It extends from the `Collection` class. The `Collection` class was lifted and modified from Taylor Otwell's `Collection` class. I did not re-invent the `Collection` class, but I took (poetic) license with it.

The `Config` class can import configuration files of several type: **PHP**, **YAML** and **JSON**. Configurations can be loaded individually or by folder. Because I would rather leave configuration to its own class, I try to avoid using `Pimple Container` or `Illuminate Container` for that purpose.

Sample use of Config:

```php
// this loads the connections configuration into an immutable attributes class
$connections = new Attributes(
    Config::createFromYaml(__DIR__ . '/config/connections.yml')
);
```

-- or --

```php
// this loads all *.php configuration files (which must return an array) 
// into the Config object, which is stored in the Pimple Container.
// Configuration keys are the filename (sans extension) of the file.
// ie: `app.php` would result in $app['config']['app'] returning the array 
// contents of `app.php`
$app['config'] = Config::createFromFolder(ROOT . '<folder_name>/');
```
