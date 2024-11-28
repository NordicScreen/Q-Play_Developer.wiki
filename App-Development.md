# App Development

## How to Use Metadata in a Web App

Web apps support metadata to control the values of individual settings. To make a setting controllable by metadata:
- Add a `metadata` field to the setting when creating the web app.
- Set the value of the `metadata` field to the key of the metadata that should override the setting’s value.

Ensure the value of the `metadata` field contains only the following characters: `a-z`, `0-9`, `-`, or `_`.

Here is an example of a string setting that is controllable using metadata:

```json
    "example": {
        "type": "string",
        "label": "example field controllable by metadata",
        "required": true,
        "visible": true,
        "metadata": "language",
        "order": 20
    }
```

In this example, the `metadata` field is set to `language`, which allows the setting to be overridden dynamically on players based on the metadata provided to the player.
