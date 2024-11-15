
# Integration Scripting

## General information

_TODO_


### Integration template types

There are two types of integration templates: `webapi` and `webcapture`.

- WebApi

    Primary goal to get structured data (JSON/XML) from service APIs and make it available to apps.

- WebCapture

    Primary goal to capture screenshots and making them availbe to apps.

### Scheduling modes

Scripts will be executed in two differint ways.

- On-demand
    
    When the image is requested, generation will be initiated. A minimum refresh setting will ensure a certain time between execution jobs.

- Scheduled

    Is scheduled to run scheduled, independently of image requests.


### Structure

Integrations templates are created in two parts. The template and the resources.

- The template is the main part of an integration, and contains general settings and configurations for all resources.

    Often defines general authentication scripts or initial data retrieval.

- The resources are templates responsible for generating singe resources. Usually one specific image or dataset.

    Often used to generate image from one specific URL or retrieve data from one specific API endpoint.

### Execution and scopes

When a resource generation is initiated, it will run in x steps

- In template scope
    - Setup integration template script
    - Execute integration template script
- In resource scope
    - Setup resource script
    - Execute integration template script
- Capture image _(WebCapture type only)_

**Note** that when using variables in the scripts, the scope variables set in script by using `as` configuration or `setVariable` function, will only be available in their own scope. If defined in the template scope, it will not be defined in the resource scope or during image capturing.

**Only variables** defined in the setup at creation or variable set with the `setGlobalVariable` function will be availble in all subsequent steps.


## WebCapture or WebAPI

- [Creating WebAPI integration template](#creating-webapi-integration-template)
- [Creating WebCapture integration template](#creating-webcapture-integration-template)


# Creating WebAPI integration template

**TODO**


# Creating WebCapture integration template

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

- _For documentation of the `settings`, see [General app and integration settings](./SETTINGS.md)_
- _For documentation of the `translations`, see [App and integration translations](./TRANSLATIONS.md)_


### Integration template `setup`.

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

### Integration template `script`.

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

See the [Script Steps Specifications](#script-steps-specifications) for further information.

# Script Steps Specifications

Each script steps are structured as the following:

```
{
    function: string;
    args?: Array<unknown>;
    condition?: IntegrationScriptCondition;
    as?: string;
    frame?: string;
    order: number;
}
```

- The `function` value defines which function the step is invoking.
    - See the [WebAPI Script Functions](./FUNCTIONS_API.md) for WebAPI type.
    - See the [WebCapture Script Functions](./FUNCTIONS_WC.md) for WebCapture type.
- The `args` array should contain the function arguments.
- If the `condition` fails, the step will be skipped. See [Step conditions]
- If `as` is set, the return value of the function will be stored in this scope variable (overwriting).
- The selector for the iframe in which the function should operate.
- The `order` defines the order in which the steps are executed. Avoiding having duplicate values is not required, but recommended.

## The step `condition`

A condition has 1-3 arguments:

    ```
    condition: {
        value: string;
        operator?: "!" | "!=" | "=" | "==" | ">" | "<" | ">=" | "<=" | "elementExists";
        compare?: string;
    }
    ```
Where:

- `value` is the property for the condition.
- If the `operator` is executed on the `value` and `compare`,
    - The `elementExists` operator will work by checking if the selector in `compare` exists on the page or frame.

