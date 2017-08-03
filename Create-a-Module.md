Module creation is the core feature of this framework. It has been designed to be easy and intuitive as much as possible.

Everything starts with the creation of a subfolder in the ``modules`` folder of the plugin.

For example, let's create an ``Hello`` module, which prints 'Hello World' when the page is loaded. Directory structure should be this one now:

```
plugin
└─── modules
        └─── Hello
        │   ...
... other folders
```

Inside this folder, we'll create a single ``HelloModule`` class for this Module, but you can create as many classes as you need, and also split them in subfolders of the ``Hello`` folder for more organization.

All those classes dont't have any sign of WordPress hooks.

```php
namespace WPModular\Modules\Hello;

use WPModular\Foundation\Modules\Module;

class HelloModule extends Module
{
    public function printHello()
    {
        echo 'Hello World!';
    }
}
```
Some guidelines:
- Using PSR-4, the ``modules`` subfolder is linked to the ``WPModular\Modules`` namespace, and it must be used when defining the namespace of a new module.
- When you know that a class will contain methods that will act as WP hooks, it must extend the ``WPModular\Foundation\Modules\Module`` class.
- Methods that will be hooked to WP actions, must have public visibility.

[Next step](https://github.com/Skazzino/wpm-boilerplate-plugin/wiki/config.yml-syntax) is to create a ``config.yml`` file in the ``Hello`` folder, where we'll declare all the WP Hooks.