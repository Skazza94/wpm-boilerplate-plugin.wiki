In WPM, configuration files are located into the ``config`` path. You can add whatever configuration file you want, they're all accessible through the Config Service.

Basically, a configuration file is a PHP file, and should return an array with all the desired values that you want to store.

For example:

```php
<?php
/* myconfig.php */
return [
  'a' => [
    'z' => 101,
  ],
  'b' => 'xyz',
  'c' => 1337,
  /* And so on... */
];
```

## Service Methods

### mixed get(string $configString)

As the name suggests, this method will return a value from a specified configuration file. ``$configString`` is a "dotted notation" of the path that the function should do to retrieve the value, starting from the ``config`` folder. 

Example, using the configuration file described above:
```php
$value = app('config')->get('myconfig.a.z');
```
Will return ``101``. First member of the "dotted notation" should be the name of the PHP file (without ``.php`` extension). After that, "key path" should follow. Subfolders are not supported, so everything must be into the ``config`` path.

If only the PHP configuration filename is passed, this method will work as the ``all`` method.

### boolean has(string $configString)

Checks if a configuration file has a value, specified by the ``$configString`` parameter (which is the same "dotted notation" of the ``get`` method).

Example:
```php
app('config')->has('myconfig.a.z'); /* will return true */
app('config')->has('myconfig.a.y'); /* will return false */
```
### mixed all(string $config)

Retrieves all the values of a configuration file, which is specified by the ``$config`` parameter.

Example:

```php
app('config')->all('myconfig'); /* will return all the array described above */
```