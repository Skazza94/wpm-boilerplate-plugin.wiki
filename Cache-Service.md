WPM uses Symfony's [Cache](https://symfony.com/doc/current/components/cache.html) to handle a filesystem-based cache, which is located into the ``cache`` folder.

Default cache configuration can be found into the ``config/wp_modular.php`` file:

```php
/* ... */
'cache' => array(
  'namespace' => 'wpm', /* Cache Namespace (subfolder of the 'cache' folder), feel free to change it */
  'ttl' => 0, /* Default lifetime (in seconds) for cache items that do not define their own lifetime, with a value 0 causing items to be stored indefinitely */
  'path' => 'cache', /* Default plugin path where cache is stored, you can change it here */
  'expires' => 90 /* Default cache minutes for some WPM elements (views, YML files, ...) */
),
/* ... */
```

## Service Methods

This Service implements all the methods provided by the **PSR's CacheInterface**. You can read each method documentation [here](https://github.com/php-fig/simple-cache/blob/master/src/CacheInterface.php).

Only one extra method has been added:

### void remember(string $key, int $ttl, callable $callback)

Retrieves an item from the cache, specified by a ``$key``, but if the item doesn't exist, the ``$callback`` passed to the method will be executed and its result will be placed in the cache for ``$ttl`` minutes.

Example: 
```php
$value = app('cache')->remember('users', 60 /* mins */, function () {
    return ['admin', 'skazza', 'king'];
});
```