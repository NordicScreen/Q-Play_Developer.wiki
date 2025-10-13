# Browser Script Functions

- [`open`](#open)
- [`close`](#close)
- [`goto`](#goto)
- [`reload`](#reload)
- [`capture`](#capture)
- [`logUrl`](#logurl)
- [`setViewport`](#setviewport)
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
- [`urlMatch`](#urlmatch)
- [`setBasicAuthorizationHeader`](#setbasicauthorizationheader)
- [`authGoogleSSO`](#authgooglesso)
- [`authMicrosoftSSO`](#authmicrosoftsso)
- [`authGitHubSSO`](#authgithubsso)
- [`authAmazonSSO`](#authamazonsso)
- [`selectOption`](#selectOption)
- [`pageHTMLInject`](#pagehtmlinject)


### `open`

Opens a new browser instance with specified configuration.

- Required number of args: 0
- Return: none
- Usage:
    ```
    {
        "function": "browser:open",
        "args": [],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "browser:open",
        "args": [],
        "order": 1
    }
    ```
- Note: Browser configuration is controlled by the integration setup's `browser` and `network` settings.

### `close`

Closes the current browser instance.

- Required number of args: 0
- Return: none
- Usage:
    ```
    {
        "function": "browser:close",
        "args": [],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "browser:close",
        "args": [],
        "order": 100
    }
    ```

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
### `capture`

Takes a screenshot of the current page or a specific element.

- Required number of args: 1
- Return: string (file path)
- Usage:
    ```
    {
        "function": "browser:capture",
        "args": [
            {                                       # [Required] Options object.
                "element": "<selector>",            # [Optional] CSS selector for element to capture.
                "clip_x": <xPosition>,              # [Optional] X position for clipping (requires clip_w and clip_h).
                "clip_y": <yPosition>,              # [Optional] Y position for clipping (requires clip_w and clip_h).
                "clip_w": <width>,                  # [Optional] Width for clipping (requires clip_w).
                "clip_h": <height>"                 # [Optional] Height for clipping (requires clip_w).
            }
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example (capture full page):
    ```
    {
        "function": "browser:capture",
        "args": [
            {}
        ],
        "as": "screenshotPath",
        "order": 10
    }
    ```
- Example (capture specific element):
    ```
    {
        "function": "browser:capture",
        "args": [
            {
                "element": "#main-content"
            }
        ],
        "as": "elementScreenshot",
        "order": 20
    }
    ```
- Example (capture clipped area):
    ```
    {
        "function": "browser:capture",
        "args": [
            {
                "clip_x": 100,
                "clip_y": 200,
                "clip_w": 800,
                "clip_h": 600
            }
        ],
        "as": "clippedScreenshot",
        "order": 30
    }
    ```

### `logUrl`

Logs the current page URL to the script log.

- Required number of args: 0
- Return: none
- Usage:
    ```
    {
        "function": "browser:logUrl",
        "args": [],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "browser:logUrl",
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
### `selectOption`

Selects one or more options in an HTML `<select>` (dropdown or multi-select).

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "browser:selectOption",
        "args": [
            "<selector>",      [Required] CSS selector for the `<select>` element.
            "<value(s)>"       [Required] Value or array of values to select (matches the `<option value=\"...\">`).
        ],
        "order": <order>
    }
    ```

- Example (Single Select):
    ```
    {
        "function": "browser:selectOption",
        "args": [
            "#dropdown",  
            "1"           
        ],
        "order": 20
    }
    ```

- Example (Multi Select):
    ```
    {
        "function": "browser:selectOption",
        "args": [
            "#multi-select",         
            ["red", "blue", "green"] 
        ],
        "order": 30
    }
    ```

### `pageHTMLInject`

Injects HTML into the page, this overrides any existing content on the page.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "function": "browser:pageHTMLInject",
        "args": [
            "<html>"                                # [Required] HTML to inject into the page, this overrides any existing content.
            {                                       # [Required] Options object.
                "timeout": <timeoutInMilliseconds>, # [Optional] Timeout in milliseconds. It is recommended to set a timeout.
                "waitUntil": <lifecycleEvent>       # [Optional] Wait until specific puppeteer life cycle event.
            }
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "browser:pageHTMLInject",
        "args": [
            "<html><body><h1>Hello World</h1></body></html>",
            {
                "timeout": 10000,
                "waitUntil": "domcontentloaded"
            }
        ],
        "order": 10
    }
    ```
