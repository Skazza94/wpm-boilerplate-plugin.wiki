WPM uses Symfony's [Cache](https://symfony.com/doc/current/components/cache.html) to handle a filesystem-based cache, which is located into the ``cache`` folder.

Default cache namespace is ``wpm``, but this can be edited into the ``config/wp_modular.php`` file:

```php
/* ... */
'cache' => array(
  'namespace' => 'wpm', /* Edit this to change the namespace */
/* ... */
```

## Service Methods

This Service implements all the methods provided by the **PSR's CacheInterface**. You can read each method documentation [here](https://github.com/php-fig/simple-cache/blob/master/src/CacheInterface.php).

Only one extra method has been added:

### void remember(string $key, int $ttl, callable $callback)

Retrieves an item from the cache, specified by a ``$key``, but if the item doesn't exist, the ``$callback`` passed to the method will be executed and its result will be placed in the cache for a ``$ttl`` minutes.

Example: 
```php
$value = app('cache')->remember('users', 60 /* mins */, function () {
    return ['admin', 'skazza', 'king'];
});
```