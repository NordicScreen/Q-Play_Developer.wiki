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

Usage: 
```
{
    "function": "goto",
    "args": [
        "<URL>" # URL to the website to capture.
    ],
    "order": <order>
}
```
Example:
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

- Name: `reload`
Usage: 
```
{
    "function": "reload",
    "args": [],
    "order": <order>
}
```
Example:
```
{
    "function": "reload",
    "args": [],
    "order": 10
}
```

### `sleep`

Pauses the script for a given duration (milliseconds).

Usage:
```
{
    "function": "sleep",
    "args": [
        <timeoutInMilliseconds>
    ],
    "order": <order>
}
```
Example (wait for 5 seconds):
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

_COMING SOON_

### `waitForNetworkIdle`

_COMING SOON_

### `click`

_COMING SOON_

### `type`

_COMING SOON_

### `scrollTo`

_COMING SOON_

### `scrollIntoView`

_COMING SOON_

### `scrollAllIntoView`

_COMING SOON_

### `hideElement`

_COMING SOON_

### `removeElement`

_COMING SOON_

### `setElementStyle`

_COMING SOON_

### `getElementBounds`

_COMING SOON_

### `getElementPosX`

_COMING SOON_

### `getElementPosY`

_COMING SOON_

### `getElementWidth`

_COMING SOON_

### `getElementHeight`

_COMING SOON_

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
