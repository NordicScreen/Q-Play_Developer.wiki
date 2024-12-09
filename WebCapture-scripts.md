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
        viewport?: { width: number, height: number }   // browser's viewport size
        timezone?: string                              // timezone like `Europe/Copenhagen`, default `UTC`
        locale?: string                                // language locale, default `en_US`,
        user_agent?: string                            // custom user agent,
        proxy?: string                                 // http proxy to use for requests,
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

## Resource script structure

### Resource template `setup`
To create a new integration resource use the following structure:
```
{
    "identifier": "Timezone",
    "name": "timezone",
    "mime_type": "image/png",
    "settings": { ... },
    "setup": { ... },
    "script": { ... }
}
```

- _For documentation of the `settings`, see [General app and integration settings](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-and-integration-settings)_

### Resource template `script`

To create a new integration resource use the following structure:
```
"setup": {
    "script_variation": "default",
    "browser": { ... },
    "capture": { ... },
    "variables": { ... }
}
```

Where:

- The `script_variation` decides which variation of the `script` is going to be executed.
- The `browser` section is optional and has the following valid structure:

    ```
    browser?: {
        viewport?: { width: number, height: number }   // Browser's viewport size
    }
    ```

- The `capture` section is optional. If defined it can have one of the two structures:

    ```
    capture?: {
        element: string,  // Select for the element to perform screencapture on.
        frame?: string    // Optional selector for frame in which the element is positioned.
    }
    ```
    or
    ```
    capture?: {
        clip_x: string | number, // coordinates for area to perform screencapture on
        clip_y: string | number,
        clip_w: string | number,
        clip_h: string | number
    }
    ```

- Variables can be defined by adding key-value pairs to the `variables` section.


## Function specifications

- [`goto`](#goto)
- [`reload`](#reload)
- [`setViewport`](#setviewport)
- [`sleep`](#sleep)
- [`waitForSelector`](#waitforselector)
- [`waitForNetworkIdle`](#waitfornetworkidle)
- [`click`](#click)
- [`type`](#type)
- [`keyPress`](#keypress)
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
- [`logVariable`](#logvariable)
- [`logVariableType`](#logvariabletype)
- [`triggerError`](#triggererror)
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

### `setViewport`

Reloads the current page.

- Required number of args: 2
- Return: none
- Usage: 
    ```
    {
        "function": "setViewport",
        "args": [
            <viewWidth>, # [Required] New width of the viewport.
            <viewHeight>  # [Required] New height of the viewport.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "setViewport",
        "args": [
            800,
            ${height}
        ],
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

### `keyPress`

Types a given text into an input field.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "keyPress",
        "args": [
            "<selector>", # [Required] Element selector.
            "<key>"       # [Required] The key to press.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "keyPress",
        "args": [
            "#search-input",
            "Enter"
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
            <yPosition>, # [Required] Y-position to scroll to (in px).
            <selector>   # [Optional] Element selector.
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

Summarize two numbers.

- Required number of args: 2
- Return: number
- Usage:
    ```
    {
        "function": "mathSum",
        "args": [
            "<number>" # [Required] First number.
            "<number>" # [Required] Second number.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "mathSum",
        "args": [
            "${variable.name}",
            100
        ],
        "as": "calcResult",
        "order": 10
    }
    ```

### `mathSubtract`

Subtracts two numbers.

- Required number of args: 2
- Return: number
- Usage:
    ```
    {
        "function": "mathSubtract",
        "args": [
            "<number>" # [Required] First number.
            "<number>" # [Required] Second number.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "mathSubtract",
        "args": [
            "${variable.name}",
            100
        ],
        "as": "calcResult",
        "order": 10
    }
    ```

### `mathMultiply`

Multiply two numbers.

- Required number of args: 2
- Return: number
- Usage:
    ```
    {
        "function": "mathMultiply",
        "args": [
            "<number>" # [Required] First number.
            "<number>" # [Required] Second number.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "mathMultiply",
        "args": [
            "${variable.name}",
            100
        ],
        "as": "calcResult",
        "order": 10
    }
    ```

### `mathDivide`

Divides two numbers.

- Required number of args: 2
- Return: number
- Usage:
    ```
    {
        "function": "mathDivide",
        "args": [
            "<number>", # [Required] First number.
            "<number>"  # [Required] Second number.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "mathDivide",
        "args": [
            "${variable.name}",
            100
        ],
        "as": "calcResult",
        "order": 10
    }
    ```

### `urlMatch`

Checks if the current URL matches a given regular expression pattern.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "urlMatch",
        "args": [
            [                # [Required] Pattern array.
                "<pattern>", # [Required] Regular expression pattern.
                "<flags>",   # [Optional] Regular expression flags.
            ],
            <invertCheck>    # [Optional] Invert match check.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example (check if pattern does *NOT* match the current URL):
    ```
    {
        "function": "urlMatch",
        "args": [
            [ "/login", "gi" ],
            true
        ],
        "order": 10
    }
    ```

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
- Return: none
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
- Return: none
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

### `logVariable`

Output variable to the logfile (cast to string).

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "logVariable",
        "args": [
            "<variable>" # [Required] The variable to be logged.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "logVariable",
        "args": [
            "${variable}"
        ],
        "order": 10
    }

### `logVariableType`

Output type of a variable to the logfile.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "logVariableType",
        "args": [
            "<variable>" # [Required] The variable to be logged.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "logVariableType",
        "args": [
            "${variable}"
        ],
        "order": 10
    }

### `triggerError`

Triggers a script error, used with conditions.

- Required number of args: 0
- Return: none
- Usage:
    ```
    {
        "function": "triggerError",
        "args": [
            "<message>" # [Optional] Error message.
        ],
        "condition": { ... },
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "triggerError",
        "args": [
            "Variable is not numeric"
        ],
        "condition": {
            "value": "${variable}",
            "operator": "isNumeric"
        },
        "order": 10
    }

### `setBasicAuthorizationHeader`

Sets a basic authorization header for HTTP requests.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "setBasicAuthorizationHeader",
        "args": [
            "<username>", # [Required] Username.
            "<password>"  # [Required] Password.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "setBasicAuthorizationHeader",
        "args": [
            "userName",
            "${secretPassword}"
        ],
        "order": 10
    }
    ```

### `authGoogleSSO`

Macro that handles login on Google's SSO login page.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "authGoogleSSO",
        "args": [
            "<username>", # [Required] Username.
            "<password>"  # [Required] Password.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "authGoogleSSO",
        "args": [
            "userName",
            "${secretPassword}"
        ],
        "order": 10
    }
    ```

### `authMicrosoftSSO`

Macro that handles login on Microsoft's SSO login page.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "authMicrosoftSSO",
        "args": [
            "<username>", # [Required] Username.
            "<password>"  # [Required] Password.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "authMicrosoftSSO",
        "args": [
            "userName",
            "${secretPassword}"
        ],
        "order": 10
    }
    ```

### `authGitHubSSO`

Macro that handles login on GitHub's SSO login page.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "authGitHubSSO",
        "args": [
            "<username>", # [Required] Username.
            "<password>"  # [Required] Password.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "authGitHubSSO",
        "args": [
            "userName",
            "${secretPassword}"
        ],
        "order": 10
    }
    ```

### `authAmazonSSO`

Macro that handles login on Amazon's SSO login page.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "authAmazonSSO",
        "args": [
            "<username>", # [Required] Username.
            "<password>"  # [Required] Password.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "authAmazonSSO",
        "args": [
            "userName",
            "${secretPassword}"
        ],
        "order": 10
    }
    ```
