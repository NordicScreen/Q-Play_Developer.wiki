# App and Integration Settings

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