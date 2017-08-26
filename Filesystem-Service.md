To easily support each type of existing storage, WPM uses [Flysystem](https://github.com/thephpleague/flysystem).

The Filesystem Service has been designed to simply the declaration and creation process even more.

## Link a new filesystem

First of all, if you want to access a new filesystem, you should declare it into the ``config/filesystem.php`` file. 

If you open it, there's already a ``plugin`` entry, which is linked to the plugin's root path and it's used by WPM to scan through its files.

But now, let's declare our new filesystem!

```php
/* Default 'plugin' fs is here ... */
  'var_filesystem' => [
    'type' => 'Local',
    'path' => '/var/www',
    'config' => [
      'disable_asserts' => true
    ]
  ],
/* ... */
```

As you can see, we have:
* **array key**: which holds the identifier of our filesystem (in this case ``var_filesystem``)
* **type** (required): which specifies the type of the Adapter to use, in this case ``Local``. For now, supported Adapters are:
  * **Local**: for Local directories
  * **Http**: custom WPM Adapter that can be used to access resources through an URL in read-only mode
* **path** (required): root path where you want to start scanning
* **config** (optional): an array of Flysystem configuration values, which will be passed to its constructor

## Service Methods

Once you've declared the filesystem into the configuration file, it can be accessed through the Filesystem Service.

### \League\Flysystem\Filesystem storage(string $name)

This method will retrieve and create a new ``Flysystem\Filesystem`` instance starting from a ``$name``, which is the array key identifier used in the configuration file.

Example, using the configuration above:
```php
$fs = app('filesystem')->storage('var_filesystem');
```

Now that we have a ``Flysystem\Filesystem`` instance into the ``$fs`` variable, you can call its public methods, which are described [here](https://flysystem.thephpleague.com/api/).