# FAQ

## Nothing's displayed except a link to this page

It looks like no plugins have been loaded. You'd need to provide plugins on your "editor" folder.
Here's an example tree structure of what your editor folder may look like :
```
└───editor
    ├───plugins
    │   ├───plugin_name
    │   │   │   plugin.json
    │   │   ├───some_folder
    │   │   │       a_file.txt
    │   │   │       dolphin.exe
    │   │   ├───scripts
    │   │   │   └───main_lib
    │   │   │           main_lib.js
    │   │   │
    │   │   └───styles
    │   │           ui.css
    │   │
    │   └───other_plugin_name
    │   │   │    ...

```

The `plugin.json` file will be scanned for mainly 3 key :
```json
{
    "id": "plugin_name",
    "styles": [
        "styles/ui.css"
    ],
    "scripts": [
        "scripts/main_lib/main_lib.js"
    ]
}
```

* `id` should be unique amongst plugins and identify both the folder name and the plugin
* `styles` is an optional array of CSS files to load (path is relative to plugin's root directory)
* `scripts` is an optional array of JS files to load (path is relative to plugin's root directory)