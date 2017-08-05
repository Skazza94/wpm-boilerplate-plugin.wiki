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
  # .. or Procedural Way ..
    function: "printHello"
  tags:
    - { tag: "init", priority: 999, args: 1 }
```

- ``type``: type of hook to handle, ``action`` in this case (**ALWAYS** required)
- ``handler``: action which will be executed when the hook is triggered (required)
  - OOP-way:
    - ``class``: class name which will handle the action, without the base namespace (required)
    - ``method``: method name which will be executed (required)
    - ``properties``: array with values that should be passed to the class constructor (as single values) (optional)
  - Procedural way
    - ``function``: holds the function name to execute
- ``tags``: array that holds all the WordPress or custom tags (required)
  - ``tag``: name of the action to which the handler is hooked (required)
  - ``priority``: used to specify the order in which the functions associated with a particular action are executed. Lower numbers correspond with earlier execution, and functions with the same priority are executed in the order in which they were added to the action (optional, default ``10``)
  - ``args``: the number of arguments the function accepts (optional, default ``1``)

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
  # .. or Procedural Way ..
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
- ``url``: script path, which will automatically start from the plugin's root folder (required)
- ``dependencies``: array with all the script dependencies. They should be registered by other hooks before of the script that will use them (optional)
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
  - ``media``: the media for which this stylesheet has been defined. Accepts media types like ``all``, ``print`` and ``screen``, or media queries like ``(orientation: portrait)`` and ``(max-width: 640px)`` (optional, default ``all``)

### Do an action on plugin's activation
```yaml
- type: "activation"
  handler:
    class: "Hello\\HelloModule"
    method: "printHello"
  # .. or Procedural Way ..
```

- Almost the same as an action hook. Except for the ``tags`` property
  - Only ``type`` and ``handler`` are required here

### Do an action on plugin's deactivation
```yaml
- type: "deactivation"
  handler:
    class: "Hello\\HelloModule"
    method: "printHello"
  # .. or Procedural Way ..
```
- Only ``type`` changes, everything else is the same as an activation hook

### Add a Cron Task
```yaml
- type: "cron"
  handler:
    class: "Hello\\HelloModule"
    method: "printHello"
    properties:
      - "Skazza"
  # .. or Procedural Way ..
    function: "printHello"
  tags:
    - { tag: "my_cron_task", interval: "daily @ 03:00", priority: 999, args: 1 }
```

- Almost the same as an action hook
  - ``type`` is ``cron``
  - Each ``tags`` entry has an ``interval`` property: how often the event should reoccur (required, valid values ``hourly``, ``twicedaily``, ``daily``)
      - Valid values can be followed by a `` @ HH:mm`` (24h format) which is when execute the cron for the first time. If omitted, current timestamp will be used.   
      - New intervals can by registered in the Cron Manager, using this function.