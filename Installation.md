To install this package you will need:

- PHP 5.5

You must then modify your `composer.json` file and run `composer update` to include the latest version of the package in your project.

```json
"require": {
    "sunel/layout-core": "*"
}
```

Or you can run the `composer require` command from your terminal.

```bash
composer require sunel/layout-core
```

> At this time the package is still in a developmental stage and as such does not have a **stable** release.


## Layout setup

Layout provides a single Factory class where dependence are injected through constructor.

```php
$page = new \Layout\Core\PageFactory(
 \Layout\Core\Contracts\EventsDispatcher $events,
 \Layout\Core\Contracts\ConfigResolver $config,
 \Layout\Core\Contracts\Profiler $profiler,
 \Layout\Core\Contracts\Cacheable $cache
);
``` 

For all the dependence only the `interface` is provided, it the responsibility of the developer to implement it.

* [\Layout\Core\Contracts\EventsDispatcher](https://github.com/sunel/layout-core/wiki/Events#eventsdispatcher-contract)
* [\Layout\Core\Contracts\ConfigResolver](https://github.com/sunel/layout-core/wiki/Configuration#configresolver-contract)
* [\Layout\Core\Contracts\Profiler](https://github.com/sunel/layout-core/wiki/Profiler#profiler-contract)
* [\Layout\Core\Contracts\Cacheable](https://github.com/sunel/layout-core/wiki/Cacheable#cacheable-contract)

[Configuration →](https://github.com/sunel/layout-core/wiki/Configuration)
