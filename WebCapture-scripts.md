# WebCapture scripts

## Template script structure

To create a new integration template use the following structure:
```
{
    "name": "WebBrowserTools",
    "type": "webcapture",
    "icon": "/images/integrations/default.svg",
    "description": "Test integration to test and demonstrate the \"timezone\" and \"locale\" setup parameters and to see general information about the browser that is running the script.",
    "settings": { ... },
    "setup": { ... },
    "script": { ... },
    "translations": { ... }
}
```

- _For documentation of the `settings`, see [General app and integration settings](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-and-integration-settings)_
- _For documentation of the `translations`, see [App translations](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-Translations)_


### Integration template `setup`

The general structure of the `setup` section:

```
"setup": {
    "script_version": "v1.0",
    "script_variation": "default",
    "browser": { ... },
    "variables": { ... }
}
```

Where:

- The `script_version` defines the scripting version with major _(might break compatible)_ and minor _(backwards compatible)_ version.

    Only `v1.0` is currently recommended.

- The `script_variation` decides which variation of the `script` is going to be executed.
- The `browser` section is optional and has the following valid structure:

    ```
    browser?: {
        options?: {}                                   // not yet documented
        viewport?: { width: number, height: number }   // Browser's viewport size
        timezone?: string                              // timezone like `Europe/Copenhagen`, default `UTC`
        locale?: string                                // language locale, default `en_US`
    }
    ```

- Variables can be defined by adding key-value pairs to the `variables` section.

### Integration template `script`

The general structure of the `script` section:

```
"script": {
    "default": {
        "steps": [ { ... }, { ... } ]
    },
    "alternative": {
        "steps": [ { ... }, { ... } ]
    }
}
```

The `default` and `alternative` keys here are examples of variations. The variation used is defined in the `setup` section's `script_variation` value.

The `steps` is an array of steps to execute during script execution.

See the [Script Steps Specifications](https://github.com/NordicScreen/Q-Play_Developer/wiki/Script-Steps-Specifications) for further information.

## Function specifications

_COMING SOON_
