# WebAPI scripts

## Template script structure

To create a new integration template use the following structure:
```
{
    "name": "Q-Play Rest API",
    "type": "webapi",
    "icon": "/images/integrations/default.svg",
    "description": "Implementation to test API integrations.",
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
    "variables": { ... }
}
```

Where:

- The `script_version` defines the scripting version with major _(might break compatible)_ and minor _(backwards compatible)_ version.

    Only `v1.0` is currently recommended.

- The `script_variation` decides which variation of the `script` is going to be executed.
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

## Resource script structure

### Resource template `setup`

_COMING SOON_

### Resource template `script`

_COMING SOON_

## Function specifications

- [`createObject`](#createobject)
- [`setVariable`](#setvariable)
- [`setGlobalVariable`](#setglobalvariable)


### `sendRequest`

_COMING SOON_

### `createObject`

Create an object and store it in a scope variable.

- Required number of args: 0
- Return: number
- Usage:
    ```
    {
        "function": "createObject",
        "args": [
            {} # [Optional] An object with properties, empty object will be created if omitted.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "createObject",
        "args": [
            { "value": 123 }
        ],
        "as": "myObject",
        "order": 10
    }
    ```

### `setVariable`

Assigns a value to a scope variable.

- Required number of args: 1
- Return: number
- Usage:
    ```
    {
        "function": "setVariable",
        "args": [
            "<value>" # [Required] The value to be set.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "setVariable",
        "args": [
            "new value"
        ],
        "as": "myVariable",
        "order": 10
    }

### `setGlobalVariable`

Assigns a value to a global variable.

- Required number of args: 1
- Return: number
- Usage:
    ```
    {
        "function": "setGlobalVariable",
        "args": [
            "<value>" # [Required] The value to be set.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "setGlobalVariable",
        "args": [
            "new value"
        ],
        "as": "myVariable",
        "order": 10
    }

### `setResult`

_COMING SOON_
