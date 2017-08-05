After [creating Module objects](https://github.com/Skazzino/wpm-boilerplate-plugin/wiki/Create-a-Module), we need to create the ``config.yml`` file. 

This file will contain all the WordPress hooks using a dichiarative approach, which is more flexible.

YAML file is an array of hooks (so, remember the ``-``). Basic syntax for each hook has:
- ``type``: type of hook to handle, they'll be explained later
- ``handler``: class (with constructor args)/method or function which will be connected to the hook
- ``tags``: array of objects which will define WP hook names or custom names to associate with that handler

### add_action's YAML version
```yaml
- type: "action"
  handler:
    class: "Admin\\AdminPercentagePage"
    method: "addAdminMenu"
  tags:
    - { tag: "admin_menu" }
```