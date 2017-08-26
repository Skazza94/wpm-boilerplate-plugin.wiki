WPM Boilerplate Project has a ``.env`` file (which is managed by [DotEnv](https://github.com/vlucas/phpdotenv)) in the root directory. This file holds some plugin's information which are related with the environment where WPM is running:

* **USE_CACHE**: whether you want to use cache (for YML files and other files) or not.
  * RECOMMENDED: ``false`` in development, ``true`` in production.

Of course, if you need to store new values which are environment-related, you can add them here.

## Service Methods

To access the values stored in the ``.env`` file, the Environment Service will help you.

### string get(string $key)

Retrieves an item from the environment, specified by a ``$key``.

Example:
```php
$use_cache = app('env')->get('USE_CACHE'); /* will return true or false */
```

### void set(string $key, string $value)

Adds a new ``$value`` to the environment, associated with a specific ``$key``. This is not recommended to use, but it has been added for interface-coherence.

Example:
```php
app('env')->set('ANOTHER_CACHE', 5);
```