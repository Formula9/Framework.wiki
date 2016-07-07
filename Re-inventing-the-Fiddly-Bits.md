# Re-inventing the Fiddly Bits

If you read the Home page of this WIKI then you know I said not to re-invent the fiddly bits. But, there is much of Formula Nine that will appear to be re-invented. Some of it is based on code I have written (and re-written) a number of times since first starting with PHP in 2005. Things have changed since then, and every mother's son or daughter has either rewritten common features or import features written by every other mother's son or daughter. It's the nature of the beast.

## Configuration

Configuration, often an argument waiting to happen, is handled by the `Config` class in Formula Nine. It extends from the `Collection` class. The `Collection` class was lifted and modified from Taylor Otwell's `Collection` class. I did not re-invent the `Collection` class, but I took (poetic) license with it.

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
// this loads all *.php configuration files (which must return an array) into
// the Config object, which is stored in the Pimple Container.
// Configuration keys are the filename (sans extension) of the file.
// ie: app.php would result in $app['config']['app'] returning the array contents of app.php
$app['config'] = Config::createFromFolder(ROOT . '<folder_name>/');
```

## Containers

I re-invented a container, but its not as bad as it seems.

Because **Formula Nine** supports both **Silex** (and **Symfony** by extension) and some **Laravel** packages, the framework employs both `Pimple Container` and `Illuminate Container`. This is accomplished through the `Forge` and `Nine\Container` classes. `Nine Container` is a knock-off of `Illuminate Container`. `F9\Application` extends `Silex\Application`, which itself extends from `Pimple Container`. However, `Forge` is compatible with `Illuminate Container` while encapsulating the **Silex** internal `Pimple Container` for the purpose of finding references in either (or both). So not really re-inventing - just re-imagining for a purpose.

It is the intention within Formula Nine to separate, where possible, configuration from service locating from dependency injection. This is sometimes difficult to do considering a) how much Silex developers like storing configuration values in the container, and b) because Silex developers really enjoy using abstract names that are difficult to relate directly to the class they represent. Not that I'm looking down on anyone.

This is partly why the `Forge` acts as a multiplexing container - able to request from either container while only ever registering with the internal `Illuminate Container`. The `F9\Application` class, a sub-species of `Silex\Application`, manages the contents of the internal `Pimple Container`. Confused yet?

By way of example:

Typical Pimple charging:

```php
$app['illuminate.container'] = function () { return $this->container; };
$app['illuminate.events'] = function ($app) { return new IlluminateDispatcher($app['illuminate.container']); };
$app['filesystem'] = function () { return new Filesystem(); };
$app['composer'] = function ($app) { return new Composer($app['filesystem']); };
```

Related Forge charging: (Note in this example, Forge interprets non-callable values as instances.)

```php
// bind with the illuminate container (Forge, actually.)
$this->container->add([Filesystem::class, 'filesystem'], $app['filesystem']);
$this->container->add([Composer::class, 'composer'], $app['composer']);
$this->container->add(\Illuminate\Contracts\Container\Container::class, $app['illuminate.container']);
```

Dynamic Dependency Injection (the business of collecting dependencies for controllers, other classes and closure/callables) is handled by the Formula Nine `Reflector` class. Also provided is the  `InjectingControllerServiceProvider` class for injecting dependencies into the `Symfony Controllers` used by Silex.

# Views

