# Basic Script Functions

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
