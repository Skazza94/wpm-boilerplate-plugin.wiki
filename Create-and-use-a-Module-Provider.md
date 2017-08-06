Module Providers have been designed to load Modules from a path which is different from the ``modules`` default folder. 

### Example
For example, we've a bunch of Modules which we use in a lot of projects. We can create a Composer package which wraps them, so we can easily include them in other projects and fix things in just one place.

But how can we load those Modules from the Composer package? Using a **Module Provider** of course!

Let's use our beautiful ``HelloModule`` as example. Want to use it on other projects, so we create a Composer package, with this directory structure:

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

Keep in mind the modules namespace, it'll be used later.

### How it works
If you open the ``services`` folder, you'll see a ``ModuleProviders`` subfolder, which contains the ``DefaultModuleProvider`` class. This is the class which makes the framework able to load the Modules from the ``modules`` folder. This class extends ``WPModular\Foundation\Modules\ModuleProvider`` and implements all its abstract methods.

Methods that must me implemented are:

- **register()**
- **usesNamespace()**
- **usesFolder()**

This provider is then registered into ``config/hooker.php`` file. There's a ``providers`` array which contains the default provider class name reference.

```php
<?php

namespace WPModular\ModuleProviders;

use WPModular\Foundation\Modules\ModuleProvider;

class DefaultModuleProvider extends ModuleProvider
{
    public function register()
    {}

    public function usesNamespace()
    {
        return 'WPModular\\Modules';
    }

    public function usesFolder()
    {
        return $this->app->getRootPath() . DIRECTORY_SEPARATOR . 'modules';
    }
}
```