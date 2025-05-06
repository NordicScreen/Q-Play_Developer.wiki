# App and Integration Settings

## General structure

Example of a setting:

```json
{
  "type": "string",
  "label": "Language",
  "default": "en",
  "required": false,
  "visible": true,
  "secret": false,
  "debounce": false,
  "section": "primary",
  "layout": "default",
  "alignment": "default",
  "description": "Browser language",
  "order": 30,
  "conditions": { ... }
}
```


- `type`: The type of setting (see types below).
    - The `boolean` setting creates a boolean value.
    - The `string`, `text` and `password` settings creates a string value.
    - The `integer` and `decimal` settings creates numeric values.
    - The `range` setting see [Range slider settings](#range-slider-settings).
    - The `select` setting see [Select settings](#select-settings).
    - The `advanced_select` setting see [Advanced select settings](#advanced-select-settings).
    - The `color` setting see [Range slider settings](#range-slider-settings).
    - The `media_library` setting see [Media library settings](#media-library-settings).
- `default`: The default value.
- `label`: The text label to display for the setting.
- `required`: Whether or not the setting is required.
- `visible`: Whether or not the setting is visible.
- `secret`: Whether or not the setting is secret, which will encrypt the value before storage.
- `debounce`: Whether or not changes should be debounced.
- `section`: Which section the setting will be displayed in.
- `layout`: The layout to use. Valid values are: `default`, `narrow`, `wide`, `full`.
- `alignment`: Value alignment. Valid values are: `left`, `center`, `right`.
- `description`: Short description of the setting.
- `order`: The order which the setting should be 
- `conditions`: Optional condition (see [Making Settings Conditional](#making-settings-conditional) documentation]) documentation).



### Range slider settings

This setting displays a range slider UI which creates a numeric value.

Extra properties to use with the `range` setting

- Optional `show_input_field` to display an input field for the value.

### Select settings

This setting displays a default select-box UI with option dropdown.

Extra properties to use with the `select` setting

- `options`: An array of available options, example:
    ```
    "options": [
        {
            "label": "First option",
            "value": "1",
            "paid_level": 1
        },
        {
            "label": "Second option",
            "value": "2"
        }
    ]
    ```

_The `paid_level` attribute prevents customers in using this option, without a subscription that adds this level or higher._

### Advanced select settings

_COMMING SOON_

### Color palette settings

_COMMING SOON_

### Media library settings

This setting displays a button to open the media library to select a file.

Extra properties to use with the `media_library` setting

- `origin`: _TODO_
- `mime_group`: Full mime-type (eg. `image/png`) or group (eg. `image`, `video`, etc)
    ```


## Making Settings Conditional

You can make settings conditional based on the values of other settings. This allows for dynamic control of visibility and interactivity in your application’s interface.

### How to Add Conditions to a Setting
To add conditions to a setting:
1. Add a `conditions` field to the setting.
2. The `conditions` field expects an object, where each property corresponds to the key of another setting.
3. Each property in the `conditions` object contains the following fields:
   - **`type`**: Defines the type of condition. Possible values are:
     - `hide`: The setting will be hidden unless the condition is met.
     - `disable`: The setting will be disabled unless the condition is met.
   - **`value`**: Specifies the value the referenced setting must have for the condition to be met.

### Behavior of Conditional Settings
- **`hide`**: The setting will not be visible unless the condition is satisfied.
- **`disable`**: The setting will be visible but inactive until the condition is satisfied.

### Example

Here is an example of a setting with a condition:

```json
"token": {
  "type": "string",
  "label": "Language",
  "required": false,
  "visible": true,
  "order": 30,
  "conditions": {
    "url": {
      "type": "hide",
      "value": "example.com"
    }
  }
}
```

In this example:
- The setting will be hidden until the `url` setting has a value of `"example.com"`.
