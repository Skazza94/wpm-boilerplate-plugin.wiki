After [creating Module objects](https://github.com/Skazzino/wpm-boilerplate-plugin/wiki/Create-a-Module), we need to create the ``config.yml`` file. 

This file will contain all WordPress hooks using a dichiarative approach, which is more flexible. YAML file is an array of hooks (so, remember the ``-``).

## config.yml supported hooks

In the following section, all supported hooks are explained, with all supported parameters (for example purposes, the ``HelloModule`` will be used).

### Add an Action (add_action)
```yaml
- type: "action"
  handler:
    class: "Hello\\HelloModule" #Don't include the WPModular\Modules namespace.
    method: "printHello"
    properties:
      - "Skazza"
  tags:
    - { tag: "init", priority: 999, args: 0 }
```

- ``type``: type of hook to handle, ``action`` in this case (**ALWAYS** required)
- ``handler``: class (with constructor args)/method or function which will be executed when the hook is triggered (required)
  - ``properties``: array with all the values which will be passed to the class constructor (only valid when using class/method) (optional)
- ``tags``: holds all the WordPress or custom tags which you want to connect to that handler. All its parameters are the same of the **add_action** function (required)

If we want to use a function instead of a class to handle the specific hook:
```yaml
- type: "action"
  handler:
    function: "printHello"
  tags:
    - { tag: "init", priority: 999, args: 0 }
```

- ``handler`` should have a ``function`` property which will hold the function name

### Add a Filter (add_filter)
```yaml
- type: "filter"
  #... same as action
```

- Only ``type`` changes, everything else is the same as an action hook

### Add a Shortcode (add_shortcode)
```yaml
- type: "shortcode"
  handler:
    class: "Hello\\HelloModule"
    method: "printHello"
    properties:
      - "Skazza"
  tags:
    - { tag: "print_hello" }
```

- ``tag`` must be shortcode's name
- ``args`` and ``priority`` are disabled here
- If the shortcode has parameters, check how to handle them [here](https://developer.wordpress.org/reference/functions/add_shortcode/)

### Enqueue a Script
```yaml
- type: "script"
  id: "script-id"
  url: "bin/my-script.js"
  dependencies:
    - "jquery"
  pages:
    - "frontend"
    - "admin"
    - "login"
  infooter: true
```
- ``id``: script identifier, will we be used to populate the id HTML tag (required)
- ``url``: script path, which will start from the plugin's root folder (required)
- ``dependencies``: array with all the script dependencies. They should be registered before the script that will use them (optional)
- ``pages``: array which holds where we want to print the script (optional, default ``frontend``. But only ``frontend``, ``admin``, ``login`` values are allowed)
- ``infooter``: boolean used if we want to enqueue the script before ``</body>`` instead of in the ``<head>`` (optional, default ``false``)

### Enqueue a Style
```yaml
- type: "style"
  id: "style-id"
  url: "bin/my-style.css"
  pages:
    - "frontend"
    - "admin"
    - "login"
  dependencies:
    - "bootstrap"
  media: "all"
```
- Same as a script hook, the main difference is the ``media`` property
- ``media``: the media for which this stylesheet has been defined. Accepts media types like 'all', 'print' and 'screen', or media queries like '(orientation: portrait)' and '(max-width: 640px)' (optional, default ``all``)

### Do an action on plugin's activation
```yaml
- type: "activation"
  handler:
    class: "Hello\\HelloModule"
    method: "printHello"
```

- Almost the same as an action hook. Except for the ``tags`` property
- Only ``type`` and ``handler`` are required here

### Do an action on plugin's deactivation
```yaml
- type: "deactivation"
  handler:
    class: "Hello\\HelloModule"
    method: "printHello"
```
- Only ``type`` changes, everything else is the same as an activation hook