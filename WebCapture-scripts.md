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

- [`goto`](#goto)
- [`reload`](#reload)
- [`sleep`](#sleep)
- [`waitForSelector`](#waitforselector)
- [`waitForNetworkIdle`](#waitfornetworkidle)
- [`click`](#click)
- [`type`](#type)
- [`scrollTo`](#scrollto)
- [`scrollIntoView`](#scrollintoview)
- [`scrollAllIntoView`](#scrollallintoview)
- [`hideElement`](#hideelement)
- [`removeElement`](#removeelement)
- [`setElementStyle`](#setelementstyle)
- [`getElementBounds`](#getelementbounds)
- [`getElementPosX`](#getelementposx)
- [`getElementPosY`](#getelementposy)
- [`getElementWidth`](#getelementwidth)
- [`getElementHeight`](#getelementheight)
- [`mathSum`](#mathsum)
- [`mathSubtract`](#mathsubtract)
- [`mathMultiply`](#mathmultiply)
- [`mathDivide`](#mathdivide)
- [`urlMatch`](#urlmatch)
- [`createObject`](#createobject)
- [`setVariable`](#setvariable)
- [`setGlobalVariable`](#setglobalvariable)
- [`setBasicAuthorizationHeader`](#setbasicauthorizationheader)
- [`authGoogleSSO`](#authgooglesso)
- [`authMicrosoftSSO`](#authmicrosoftsso)
- [`authGitHubSSO`](#authgithubsso)
- [`authAmazonSSO`](#authamazonsso)


### `goto`

Direct the browser to go to a specific website/URL.

- Required number of args: 1
- Return: none
- Usage: 
    ```
    {
        "function": "goto",
        "args": [
            "<URL>" # [Required] URL to the website to capture.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "goto",
        "args": [
            "https://webbrowsertools.com/timezone/"
        ],
        "order": 10
    }
    ```

### `reload`

Reloads the current page.

- Required number of args: 0
- Return: none
- Usage: 
    ```
    {
        "function": "reload",
        "args": [],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "reload",
        "args": [],
        "order": 10
    }
    ```

### `sleep`

Pauses the script for a given duration (milliseconds).

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "sleep",
        "args": [
            <timeoutInMilliseconds> # [Required] Number of milliseconds to sleep.
        ],
        "order": <order>
    }
    ```
- Example (wait for 5 seconds):
    ```
    {
        "function": "sleep",
        "args": [
            5000
        ],
        "order": 10
    }
    ```

### `waitForSelector`

Waits for a specific DOM element to appear on the page before proceeding.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "waitForSelector",
        "args": [
            "<selector>",                          # [Required] Element selector.
            {                                      # [Optional] Options array.
                "timeout": <timeoutInMilliseconds> # [Optional] Max time to wait before giving up.
            }
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "waitForSelector",
        "args": [
            "#button-submit",
            { "timeout": 10000 }
        ],
        "order": 10
    }
    ```

### `waitForNetworkIdle`

Pauses execution until the network activity reduces to a specified level, useful for ensuring page loads completely.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "waitForNetworkIdle",
        "args": [
            {                                 # [Required] Options array.
                "concurrency": <concurrency>, # [Optional] Number of concurrent request that are allowed to consider network idle
                "idleTime": <idleTime>        # [Optional] Number of milliseconds the network must be idle in before continuing
            }
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "waitForNetworkIdle",
        "args": [
            { "concurrency": 2, "idleTime": 500 }
        ],
        "order": 10
    }
    ```

### `click`

Simulates a click on a specified element.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "click",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "click",
        "args": [
            "#submit-button"
        ],
        "order": 10
    }
    ```

### `type`

Types a given text into an input field.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "type",
        "args": [
            "<selector>", # [Required] Element selector.
            "<text>"      # [Required] Text to type in the input field.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "type",
        "args": [
            "#username",
            "testUser"
        ],
        "order": 10
    }
    ```

### `scrollTo`

Scrolls the page by a specific position from top-left corner.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "scrollTo",
        "args": [
            <xPosition>, # [Required] X-position to scroll to (in px).
            <yPosition>  # [Required] Y-position to scroll to (in px).
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "scrollTo",
        "args": [
            0,
            500
        ],
        "order": 10
    }
    ```

### `scrollIntoView`

Scrolls the page until a specified element is in view.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "scrollIntoView",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "scrollIntoView",
        "args": [
            "#main-content"
        ],
        "order": 10
    }
    ```

### `scrollAllIntoView`

Loops though all elements found for the `selector` and in turn scrolls the page to make them visible.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "scrollIntoView",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "scrollIntoView",
        "args": [
            "img"
        ],
        "order": 10
    }
    ```

### `hideElement`

Hides a specified element on the page by setting its visibility.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "hideElement",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "hideElement",
        "args": [
            "#top-menu"
        ],
        "order": 10
    }
    ```

### `removeElement`

Removes a specified element on the page from the DOM.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "removeElement",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "removeElement",
        "args": [
            "#top-menu"
        ],
        "order": 10
    }
    ```

### `setElementStyle`

Sets or overwrite a css property on a specified element.

- Required number of args: 3
- Return: none
- Usage:
    ```
    {
        "function": "setElementStyle",
        "args": [
            "<selector>",    # [Required] Element selector.
            "<cssProperty>", # [Required] The CSS property to set.
            "<newValue>"     # [Required] New value for the CSS property.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "setElementStyle",
        "args": [
            "#top-menu"
        ],
        "order": 10
    }
    ```

### `getElementBounds`

Get the bounds (position and size) of a specific element.

- Required number of args: 1
- Return: object {x: number, y: number, width: number, height: number}
- Usage:
    ```
    {
        "function": "getElementBounds",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "getElementBounds",
        "args": [
            "#top-menu"
        ],
        "as": "topMenuBounds",
        "order": 10
    }
    ```

### `getElementPosX`

Get the x-position of a specific element.

- Required number of args: 1
- Return: number
- Usage:
    ```
    {
        "function": "getElementPosX",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "getElementPosX",
        "args": [
            "#top-menu"
        ],
        "as": "topMenuX",
        "order": 10
    }
    ```

### `getElementPosY`

Get the y-position of a specific element.

- Required number of args: 1
- Return: number
- Usage:
    ```
    {
        "function": "getElementPosY",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "getElementPosY",
        "args": [
            "#top-menu"
        ],
        "as": "topMenuY",
        "order": 10
    }
    ```

### `getElementWidth`

Get the width of a specific element.

- Required number of args: 1
- Return: number
- Usage:
    ```
    {
        "function": "getElementWidth",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "getElementWidth",
        "args": [
            "#top-menu"
        ],
        "as": "topMenuWidth",
        "order": 10
    }
    ```

### `getElementHeight`

Get the height of a specific element.

- Required number of args: 1
- Return: number
- Usage:
    ```
    {
        "function": "getElementHeight",
        "args": [
            "<selector>" # [Required] Element selector.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "getElementHeight",
        "args": [
            "#top-menu"
        ],
        "as": "topMenuHeight",
        "order": 10
    }
    ```

### `mathSum`

_COMING SOON_

### `mathSubtract`

_COMING SOON_

### `mathMultiply`

_COMING SOON_

### `mathDivide`

_COMING SOON_

### `urlMatch`

_COMING SOON_

### `createObject`

_COMING SOON_

### `setVariable`

_COMING SOON_

### `setGlobalVariable`

_COMING SOON_

### `setBasicAuthorizationHeader`

_COMING SOON_

### `authGoogleSSO`

_COMING SOON_

### `authMicrosoftSSO`

_COMING SOON_

### `authGitHubSSO`

_COMING SOON_

### `authAmazonSSO`

_COMING SOON_
