Module Providers have been designed to load Modules from a path which is different from the ``modules`` default folder. 

### Example
For example, we have a bunch of Modules which we use in a lot of projects. We can create a Composer package which wraps them, so we can easily include them in other projects and stick things in just one place.

But how can we load those Modules from the Composer package? Using a **Module Provider** of course!

Let's use our beautiful ``HelloModule`` as an example. Want to use it on other projects, so we create a Composer package, with this directory structure:

```
HelloComposerPackage
│    composer.json
└─── src
      └─── modules
             └─── Hello
                    │   HelloModule.php
                    │   config.yml
      └─── services
             └─── Hello
                    │   HelloService.php
```
In this case, we have a ``src`` folder which contains ``modules`` and ``services``. So your ``composer.json`` should declare two PSR-4 namespaces to handle this. For example:

```json
...
"autoload": {
        "psr-4": {
            "Acme\\Modules\\": "src/modules/",
            "Acme\\Services\\": "src/services/"
        }
},
...
```

Keep in mind the modules namespace, it will be used later.

### How it works
If you open the ``services`` folder in the boilerplate project, you will see a ``ModuleProviders`` subfolder, which contains the ``DefaultModuleProvider`` class. This is the class which makes the framework able to load the Modules from the ``modules`` folder. This class extends ``WPModular\Foundation\Modules\ModuleProvider`` and implements all its abstract methods.

Methods that must be implemented are:

- **register()**: this method can be used to do whatever you want before the modules are hooked. For example you can use it to register new Services into the Application Context or register Singletons into the Container. This method is called before the Provider boots, so use it to register stuff to use elsewhere (especially, it is recommended to register cron intervals here!)
- **usesNamespace()**: this method must return the modules' base namespace declared in the ``composer.json`` file
- **usesFolder()**: this method must return the root path where the modules are located

### Create the Module Provider

This is how the ``HelloModuleProvider`` should be, we will put it into the ``src/Services/ModuleProviders`` folder of our Composer package:

```php
<?php

namespace Acme\Services\ModuleProviders;

use WPModular\Foundation\Modules\ModuleProvider;

class HelloModuleProvider extends ModuleProvider
{
    public function register()
    {
      /* Register a random singleton! */
      $this->app->singleton('mySingleton', MyClass::class); /* $this->app (ApplicationContext instance) is also available here. */
    }

    public function usesNamespace()
    {
        return 'Acme\\Modules';
    }

    public function usesFolder()
    {
        return dirname(dirname(dirname(__FILE__))) . DIRECTORY_SEPARATOR . 'modules';
    }
}
```
### Register the Module Provider

Providers are then registered into ``config/hooker.php`` file. There is a ``providers`` array which already contains the default provider class name reference (if you want, you can also disable the default ``modules`` folder by deleting this entry from the array).

Let's register our ``HelloModuleProvider`` into the plugin, after installing the Composer package:

```php
<?php

return array(
    'config_name' => 'config',
    'config_format' => 'yml',
    'providers' => array(
        \WPModular\ModuleProviders\DefaultModuleProvider::class,
        \Acme\Services\ModuleProviders\HelloModuleProvider::class,
    ),
);
```

That's it! Now also Modules from the Hello Composer Package will be registered into the plugin!