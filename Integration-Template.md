# Building Integration Templates

Integration templates define the structure and behavior of integrations that can be created and executed by the Q-Play platform. Templates provide a reusable framework for creating integrations that generate resources for Q-Play applications.

## Basic structure

The basic structure of integration templates follows a hierarchical model:

```mermaid
---
config:
    class:
        hideEmptyMembersBox: true
---
classDiagram
    class `Integration Template` {
        id: uuid
    }
    class `Template Version` {
        version: string
    }
    class `Script Template` {
        identifier: string
    }

    `Integration Template` "1" o-- "*" `Template Version`: version of
    `Template Version` "1" o-- "*" `Script Template`: scripts
```

Where:

- The `Integration Template` defines the basic template information, with unique name and id.
- A `Template Version` defines the global settings and setup for a specific version of the template.
- A `Script Template` defines an executable script which can generate resources or perform other integration tasks.


### Integration Template

The base integration template defines the basic information of the template.

Example for creating via the Rest API:
```
{
    "name": "WebBrowserTools (v2.0)",
    "type": "webapi",
    "icon": "/images/integrations/default.svg",
    "description": "Test integration to test and demonstrate the \"timezone\" and \"locale\" setup parameters and to see general information about the browser that is running the script."
}
```

- `name`: The name of the template must be globally unique across all templates.
- `type`: Is deprecated but must be set to `webapi` for compatibility.
- `icon`: URL to an icon that represents the template and integrations created from it.
- `description`: Plain text description of the integration template in general terms.


### Template Version

A template version defines the global settings and setup of a specific version of the integration template.

When created it will not immediately become available to other than the developer account it is created on. Once approved by NordicScreen, it will become available.

Note that only one unapproved version can exist at a time for the `Integration Template` and can be referred to as a draft.

Example for creating via the Rest API:

```
{
    "version": "1.0",
    "settings": { ... },
    "setup": { ... },
    "translations": { ... },
    "migration": { ... }
}
```

- `version`: The version of the template (See [Versioning](https://github.com/NordicScreen/Q-Play_Developer/wiki/Versioning) documentation).
- `settings`: Settings specifications (See [App and integration settings](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-and-integration-settings) documentation).
- `setup`: Global script setup (see [Integration script setup](#integration-script-setup)).
- `translations`: Translations for the settings (see [Translations](https://github.com/NordicScreen/Q-Play_Developer/wiki/Translations) documentation).
- `migration`: Migration configuration for the template (see [Migration](https://github.com/NordicScreen/Q-Play_Developer/wiki/Migration) documentation).


### Script Template

The `script template` is a script that can be executed and which can produce resources to be used by the app- and app templates.

Example for creating via the Rest API:

```
{
    "identifier": "timezone",
    "name": "Timezone",
    "mime_type": "image/png",
    "settings": { ... },
    "setup": { ... },
    "script": {
        "default": {
            "steps": [
                ...
            ]
        }
    }
}
```

- `identifier`: A unique identifier within the `Template Version`.
- `name`: The displayed name of the script template.
- `mime_type`: Is still required, but is no longer used (deprecated).
- `settings`: Settings specifications (See [App and integration settings](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-and-integration-settings) documentation).
- `setup`: Script-specific setup configuration (see [Integration script setup](#integration-script-setup)).
- `script`: The executable script variations (see [Script Steps Specifications](https://github.com/NordicScreen/Q-Play_Developer/wiki/Script-Steps-Specifications)).


## Integration script setup

The setup is used to configure the script engine and environment before the script is executed.

The global `setup` on the `Template Version` works as the base for all `Script Templates`. When executed, the two setups will be merged, with `Script Template` setup overriding keys in the `Template Version` setup. 

The basic structure of the setup:

```
"setup": {
    "script_version": "v2.0",
    "script_variation": "default",
    "schedule": { ... },
    "resources": {
        "timezone": {
            "type": "image"
        }
    },
    "network": {
        "persisted_cookies": true,
        "timezone": "Europe/Copenhagen",
        "locale": "da_DK",
        "proxy": "http://10.0.42.55:3456",
    },
    "browser": {
        "viewport": {
            "width": 1920,
            "height": 1080,
        }
    },
    "macros": { ... },
    "variables": { ... }
}
```

- `script_version` **(only in `Template Version`)** Defines which version of the scripting engine to use. Only "v2.0" is currently valid.
- `script_variation`: **(only in `Script Template`)** Which variation of the script to use.
- `schedule`: Execution schedule (see [Scheduling](#Scheduling)).
- `resources`: Pre-defined which resources the script will generate (see [Script resource definition](#script-resource-definition)).
- `network`: The network section:
    - If `persisted_cookies` is set to `true` cookies will be saved and restored between executions.
    - `timezone` defines the timezone to use in network requests.
    - The `locale` defines the locale/language to use in network requests.
    - An HTTP proxy can be applied to all network operations, using the `proxy` setup.
- `browser`: The browser section:
    - In the `viewport` it is possible to set browser size.
- In the `macros` section it is possible to define macro functions (see [Macro functions](https://github.com/NordicScreen/Q-Play_Developer/wiki/Integration-Scripting#script-functions])).
- In the `variables` it is possible to pre-define variables for the script.

## Scheduling

There are 4 types of valid scheduling types:

- `manual`: Only executed by manual user action.
    ```
    "schedule": {
        "type": "manual"
    }
    ```
- `live`: Executed live on request.
    ```
    "schedule": {
        "type": "live"
    }
    ```
- `ondemand`: Executed on-demand, when resources are requested.
    ```
    "schedule": {
        "type": "ondemand",
        "cache_timeout": 3600,
    }
    ```
    The `cache_timeout` defines the minimum number of seconds between each execution.
- `scheduled`: Executed on static schedule, which is in cron-formatted string.
    ```
    "schedule": {
        "type": "scheduled",
        "schedule": "0 */2 * * *"
    }
    ```

## Script resource definition

To generate resources the `Script template` must declare which resources it will generate.

In the `resources` section can define one or more resources:

```
"resources": {
    "{{identifier}}": {
        "type": "image" | "data"
    }
}
```

- The `identifier` must be a name which the `App Template` can refer to.
- The `type` can be either "image" or "data" which will indicate if the image is an image or JSON data.
