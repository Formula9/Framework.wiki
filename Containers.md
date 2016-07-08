## Containers

Because **Formula Nine** supports both **Silex** (and **Symfony** by extension) and some **Laravel** packages, the framework employs both `Pimple Container` and `Illuminate Container`. This is accomplished through the `Forge` and `Nine\Container` classes. `Nine Container` is a knock-off of `Illuminate Container`. 

`F9\Application` extends `Silex\Application`, which itself extends from `Pimple Container`. However, `Forge` is compatible with `Illuminate Container` while encapsulating the **Silex** internal `Pimple Container` for the purpose of finding references in either (or both). So not really re-inventing - just re-imagining for a purpose.

It is the intention within Formula Nine to separate, where possible, configuration from service locating from dependency injection. This is sometimes difficult to do considering a) how much Silex developers like storing configuration values in the container, and b) because Silex developers really enjoy using abstract names that are difficult to relate directly to the class they represent. Not that I'm looking down on anyone.

This is partly why the `Forge` acts as a multiplexing container - able to request from either container while only ever registering with the internal `Illuminate Container`. The `F9\Application` class, a sub-species of `Silex\Application`, manages the contents of the internal `Pimple Container`. Confused yet?

By way of example:

Typical Pimple charging:

```php
$app['illuminate.container'] = function () { 
    return $this->container; };

$app['illuminate.events'] = function ($app) { 
    return new IlluminateDispatcher($app['illuminate.container']); };

$app['filesystem'] = function () { 
    return new Filesystem(); };

$app['composer'] = function ($app) { 
    return new Composer($app['filesystem']); };
```

Related Forge charging: (Note in this example, Forge interprets non-callable values as instances.)

```php
// bind with the illuminate container
$this->container->add([Filesystem::class, 'filesystem'], 
    $app['filesystem']);

$this->container->add([Composer::class, 'composer'], 
    $app['composer']);

$this->container->add(\Illuminate\Contracts\Container\Container::class,
    $app['illuminate.container']);
```

Dynamic Dependency Injection (the business of collecting dependencies for controllers, other classes and closure/callables) is handled by the Formula Nine `Reflector` class. Also provided is the  `InjectingControllerServiceProvider` class for injecting dependencies into the `Symfony Controllers` used by Silex.

## References

1. [Illuminate/Container](https://laravel.com/docs/5.2/container)
1. [Pimple/Pimple](https://github.com/silexphp/Pimple/blob/master/README.rst)