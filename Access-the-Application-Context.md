The Application Context holds all the Services/Modules instances through a Container.

It's created immediately when the plugin is loaded and it can be used to get/register Services or instantiate your own objects into the Container, which will manage the lifecycle of them.

### Access the Application Context Instance

**app() helper**

You can use the ``app`` helper function to access the Application Context global instance.

```php
$appCtx = app(); /* Will return the Application Context instance, from where you can call its methods. */
```
**$app attribute**

Both Modules and Services save an ``$app`` private attribute in their class which holds the Application Context reference. This is instantiated when the object is created.

Inside a Service/Module instance you can do:
```php
$this->app->... 
```
To access the App Context instance.