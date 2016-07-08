# Containers

## Table of Contents
1. [Introduction](#introduction)
  * [Intention](#intention)
1. [Application Containers](#application-containers)
  * [Dependency Injection](#dependency-injection)
1. [Examples](#examples)
1. [References](#references)
  
<h2 id="introduction">Introduction</h2>

Because **Formula Nine** supports both **Silex** (and **Symfony** by extension) and some **Laravel** packages, the framework employs both `Pimple Container` and `Illuminate Container`. This is accomplished through the `Forge` and `Nine\Container` classes. `Nine Container` is a knock-off of `Illuminate Container`. 

<h3 id="intention">Intention</h3>

It is the intention within Formula Nine to separate, where possible, configuration from service locating from dependency injection. This is sometimes difficult to do considering a) many Silex developers store configuration values in the container, and b) Silex developers tend to use abstract names that are difficult to relate directly to the class they represent. These are design decisions. In Formula Nine, an attempt is made (where feasible) to separate configuration from service location and/or dependency injection. There are, however, perfectly good reasons for the lines to blur at times.

<h2 id="application-containers">Application Containers</h2>

> The `Forge` acts as a multiplexing container - able to request from either container while only ever registering with the internal `Illuminate Container`. The `F9\Application` class, a sub-species of `Silex\Application`, manages the contents of the internal `Pimple Container`.

`F9\Application` extends `Silex\Application`, which itself extends from `Pimple Container`. However, `Forge` is compatible with `Illuminate Container` while encapsulating the **Silex** internal `Pimple Container` for the purpose of finding references in either (or both). Internally, `F9\Application` is synonymous with `Pimple`, while `Forge` is synonymous with `Illuminate\Container`.

<h3 id="dependency-injection">Dependency Injection</h3>

Dynamic Dependency Injection (the business of collecting dependencies for controllers, other classes and closure/callables) is handled by the Formula Nine `Reflector` class. Also provided is the  `InjectingControllerServiceProvider` class for injecting dependencies into the `Symfony Controllers` used by Silex.

<h2 id="examples">Examples</h2>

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
<h2 id="references">References</h2>

1. [Illuminate Container](https://laravel.com/docs/5.2/container)
1. [Pimple Container](https://github.com/silexphp/Pimple/blob/master/README.rst)