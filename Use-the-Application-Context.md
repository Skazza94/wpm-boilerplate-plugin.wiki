## Access a Service Instance
Example:
```php
$service = app()->get('config');
//or
$service = app('config');
```
Both will return the Config Service Instance. Of course you need to know each Service Identifier. Current identifiers are:
- **config**: Config Service
- **cache**: Cache Service
- **env**: Environment Service, uses DotEnv
- **filesystem**: Filesystem Service
- **l10n**: Localization Service
- **url**: Url Service, WordPress specific
- **view**: View Service
- **wp**: WordPress Service, almost useless now

If you create a new Service, it can be retrieved using its own identifier. ``get`` method will return ``null`` if the required object isn't into the Container.

## Create Objects

You can easily create objects, which are inserted into the Container and lazy loaded.

### create($className, $arguments)

This will create a new object instance. ``$arguments`` is passed to the class constructor, and it can be both a single value or an array of values. Example:

```php
$obj = app()->create(MyClass::class, 1);
//or
$obj = app()->create(MyClass::class, [1, 2, 3]);
```

### singleton($id, $className, $arguments)

This will create a new object instance, exactly **ONE** for this object will be in the Container. If it's already present, it won't be re-instantiated and the older instance will be returned. The ``$id`` is an unique identifier for this object. ``$arguments`` is passed to the class constructor, and it can be both a single value or an array of values. Example:

```php
$obj = app()->singleton('obj1', MyClass::class, 1);
//or
$obj = app()->singleton('obj1', MyClass::class, [1, 2, 3]);
```

The ``$id`` can be used to retrieve the instance from the Container with the ``get`` method explained above.

## Get the plugin root path

If you need the plugin root path for any reason, you can retrieve it from the App Context:

```php
$path = app()->getRootPath();
```

## Check Application status

If you need to check whether the plugin has been fully bootstrapped or not, you can use:

```php
$status = app()->isLoaded();
```

In this way, you can avoid the execution of something that should be executed just one time. The flag is set to ``true`` only after that all the ModuleProviders have been loaded.