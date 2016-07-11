# Building the Skeleton Application

## Table of Contents

1. [Introduction](#introduction)
2. [Configuration](#configuration)
    * [Configuration Files](#configuration-files) 
3. [Boot Sequence](#boot-sequence)
    * [Examining `boot.php`](#examining-the-bootphp-file)
    * [Examining `paths.php`](#examining-the-pathsphp-file)
      * [Directory Structure](#directory-structure)

<h2 id="introduction">Introduction</h2>

The Formula Nine Framework does not impose application layout or structure. As with anything created from a micro-framework, you are free to use whatever directory structure, naming conventions or architecture. The skeletal application discussed below is a sample implementation.

<h2 id="configuration">Configuration</h2>

Before booting can be successful, it is important to set any configuration setting that are required by Formula Nine or your app. Examine the following configuration files and ensure that entries are correct:

<h3 id="configuration-files">Configuration Files</h3>

| File | Purpose |
| ---- | ------- |
| config/aliases.php| simple aliases - use with care. |
| config/app.php|application settings. |
| config/auth | authorization settings (must read for admin password). |
| config/core.php | ignore unless you really need to change something. |
| config/database.php | database connections settings. (see .env) |
| debug.php | enable or disable the profiler. |
| logging.php | for log-specific settings. |
| view.php | settings for Twig, Blade and Markdown. |


<h2 id="boot-sequence">Boot Sequence</h2>

The boot sequence begins in the index.php file - which at a minimum includes the following:

**public/index.php**:

```php
require_once '../boot/boot.php';

$app->run();
```

<h3 id="examining-the-bootphp-file">Examining the boot.php file</h3>

Let's take a look at an example `boot.php` file.

**boot/boot.php**:

```php
use Auryn\CachingReflector;
use Auryn\Injector;
use F9\Application\Application;
use F9\Container\Potion;

$paths = include 'paths.php';

// see composer.json "files" section for auto-included helper paths.
include_once $paths['boot'] . 'app.php';
include_once $paths['vendor'] . 'autoload.php';

// overload the environment from /.env and set error reporting levels
(new \Dotenv\Dotenv($paths['root']))->overload();

env('DEBUG') ? error_reporting(E_ALL) : error_reporting(0);

// debug: settings and timer
if (env('DEBUG')) {
    ini_set('xdebug.max_nesting_level', 3000);
    ini_set('error_log', $paths['logs'] . 'php_error.log');
}

$potion = new Potion(new Injector(new CachingReflector()));

$app = $potion->register(include $paths['boot'] . 'dic.php')
    ->share(Application::class)
    ->make(Application::class);
```

**Sequence of events in boot.php:**

1. Load the array of path information into `$paths`.
2. Include the `app.php` function definitions file. This installs a minimum of functions that are either required or that should be available to the developer during boot.
3. Install vendor autoloading.
4. Load the environment file (`/.env`).
5. Set error reporting levels based on whether or not the app is in `DEBUG` mode.
6. Set the `$app` variable to a newly created `Application` object.

<h3 id="examining-the-pathsphp-file">Examining the paths.php file</h3>

**boot/paths.php**:

```php
if ( ! defined('ROOT')) {
    // one root to serve them all
    define('ROOT', dirname(__DIR__) . '/');
    
    define('API',           ROOT      . 'app/api/');
    define('APP',           ROOT      . 'app/');
    define('BOOT',          ROOT      . 'boot/');
    define('CACHE',         ROOT      . 'local/cache/');
    define('CONFIG',        ROOT      . 'config/');
    define('DOMAIN',        APP       . 'Actors/');
    define('COMMANDS',      APP       . 'Console/Commands/');
    define('DATABASE',      ROOT      . 'db/');
    define('CONTROLLERS',   DOMAIN    . 'Controllers/');
    define('LOGS',          ROOT      . 'local/logs/');
    define('RESOURCES',     APP       . 'Resources/');
    define('STORAGE',       ROOT      . 'local/storage/');
    define('VENDOR',        ROOT      . 'vendor/');
    define('VIEWS',         RESOURCES . 'views/');

    /** relative paths */
    define('ASSETS',                    '/resources/assets/');
    define('FONTS',         ASSETS    . 'fonts/');
    define('IMAGES',        ASSETS    . '/images/');
    define('SCRIPTS',       ASSETS    . 'js/');
    define('STYLESHEETS',   ASSETS    . 'css/');
}

return ($paths = [
    'app'         => APP,
    'api'         => API,
    'boot'        => BOOT,
    'boot.assets' => BOOT . 'assets/',
    'cache'       => CACHE,
    'config'      => CONFIG,
    'controllers' => CONTROLLERS,
    'database'    => DATABASE,
    'db'          => DATABASE,
    'logs'        => LOGS,
    'public'      => ROOT . 'public/',
    'resources'   => RESOURCES,
    'root'        => ROOT,
    'storage'     => STORAGE,
    'vendor'      => VENDOR
    'views'       => VIEWS,
]);

```

<h4 id="directory-structure">Directory Structure</h4>

The `paths.php` file contents define the general directory structure for the application. Editing the `paths.php` file allows you to move directories around, or crate new ones, according to your tastes and naming conventions. The above paths definition results in the following (expanded) directory structure:

```
[root]
    nine (the console app)
    psy.php (for framework-aware psysh startup)
    ->app (application domain)
        routes.php (application level routes)
        ->Actors (Anything that acts on an event)
            ->Composers (view composers)
            ->Controllers (route controllers)
            ->Events (application domain events)
            ->Listeners (application domain listeners)
        ->Console (local console domain)
            ->Commands (local console commands)
        ->Providers (application domain service providers)
        ->Middleware (application domain middleware)
        ->Resources (shared application domain resources)
            ->views (common view resources)
                ->assets (shared assets)
                ->templates (shared templates)
                    ->default (default style templates)
    ->boot
        app.php (application functions)
        boot.php (bootstrap sequence)
        console.php (bootstrap the console)
        paths.php (application and framework paths)
        ->assets (bootstrapping assets)
            debug.php (debugging functions)
            Installer.php (the installer class)
            library.php (library functions)
            support.php (support functions)
    ->config
    ->db (database)
        ->migrations
        ->models
        ->seeds
    ->local
        ->bin
        ->cache
        ->logs
        ->storage
    ->public
        index.php
        ->images
        ->resources
            ->assets
                ->css
                ->fonts
                ->images
                ->js
    ->tests
    ->(vendor)
```
