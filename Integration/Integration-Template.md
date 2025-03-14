# Building Integration Templates

## General information

## Basic structure

The basic structure of integration templates:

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

Where

- The `Integration Template` defines the basic template information, with unique name and id.
- A `Template Version` defines the global settings and setup (for the version).
- A `Script Template` defines an executable script which can generate resources or perform other integration tasks.


## Integration Template

The base integration template defines the basic information of the template.

- `name`: The name of the template must be globally unique.
- `type`: Is `deprecated` but must be set to `webapi`.
- `icon`: Icon to represent template and integrations (URL).
- `icon`: Plain text describing of the integration template in general terms.


Example for creating via the Rest API:
```
{
    "name": "WebBrowserTools (v2.0)",
    "type": "webapi",
    "icon": "/images/integrations/default.svg",
    "description": "Test integration to test and demonstrate the \"timezone\" and \"locale\" setup parameters and to see general information about the browser that is running the script."
}
```

## Template Version

A template version defines the global setings and setup of a specific version of the integration template.

- `version`: The version of the template (see [App and integration versioning](Template-Versioning])).
- `settings`: Global settings specifications (see [App and integration settings](Template-Versioning])).
- `setup`: see [Global integration setup](#global-integration-setup).
- `translations`: The version of the template (see [App and integration templates](Template-Versioning])).
- `migration`: The version of the template (see [App and integration migration](Template-Versioning])).


Example for creating via the Rest API:

```
{
    "version": "1.0",
    "settings": { ... },
    "setup": { ... },
    "translations": {},
    "migration": {}
}
```


### Global integration setup

The global setup on the `Template Version` works as the base for all `Script Templates`. When executed, the two setups will be merged, with `Script Template` setup overriding keys in the `Template Version` setup.

The basic structure of the setup:
```
"setup": {
    "script_version": "v2.0",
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

- The `script_version` defines which version of the scripting engine to use. Only "v2.0" is currently valid.
- If `network.persisted_cookies` is set to `true` cookies will be saved and restored between executions.
- `network.timezone` defines the timezone to use in network requests.
- The `network.locale` defines the locale/language to use in network requests.
- An HTTP proxy can be applied to all network operations, using the `network.proxy` setup.
- In the `browser.viewport` it is possible to set browser size.
- In the `macros` section it is possible to define macro functions (see [Macro functions](Macro-functions])).
- In the `variables` it is possible to pre-define variables for the script.


## Script Template
The `script template` is a script that is executed and which can produce resources to be used by the app- and app templates.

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
- `settings`: Settings specifications (see [App and integration settings](Template-Versioning])).
- `setup`: see [Integration script setup](#integration-script-setup).
- `script`: The executable script variations (see [Script Steps Specifications]()).


### Integration script setup

The basic structure of the setup:
```
"setup": {
    "script_variation": "default",
    "schedule": { ... },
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

- `script_variation`: Which variation of the script to use.
- `schedule`: Execution schedule (see [Scheduling](#Scheduling)).
- `network`: The network section:
    - If `persisted_cookies` is set to `true` cookies will be saved and restored between executions.
    - `timezone` defines the timezone to use in network requests.
    - The `locale` defines the locale/language to use in network requests.
    - An HTTP proxy can be applied to all network operations, using the `proxy` setup.
- `browser`: The browser section:
    - In the `viewport` it is possible to set browser size.
- In the `macros` section it is possible to define macro functions (see [Macro functions](Macro-functions])).
- In the `variables` it is possible to pre-define variables for the script.

### Scheduling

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
