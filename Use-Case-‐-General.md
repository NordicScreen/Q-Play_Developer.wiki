# General Use Cases

The following use cases can generally be useful during the development of all app types.

## Overriding default elements and defining inputs

We can use the app template settings in order to override the default behavior of specific elements of the app template, such as changing their default value, HTML element type and visibility. Since as of now we have no documentation of every app template element, the primary way to identify element names is by using your browser’s HTML inspector tool. Select the given element in the HTML inspector tool, that you would like to modify and look for the data-key attribute.

In the example below, we can clearly identify, that the select element's name (key) is `iframe_refresh_time`:

````
<select name="setting[iframe_refresh_time]" data-key="iframe_refresh_time" data-cy="setting-iframe_refresh_time_input"></select>
````

Knowing this information, here is an example modified setting, which preselects the default value of the element, as well as hides it from the user:

````
"iframe_refresh_time": {
    "type": "select",
    "default": "0",
    "visible": false
}
````

You can apply the same principles in order to create new inputs. Example:

````
"page": {
    "label": "Page",
    "type": "string",
    "default": "1",
    "visible": true
}
````

## Metadata

The Q-Cal app in your Q-Play playlist has a specific input field named “Q-Cal SignageView Code”. This can be used to define a code, that is then inserted in the URL path of which the screenshot will be taken, like so (“https://example.com/{{YOUR_SIGNAGEVIEW_CODE}}”). This field can also be controlled by metadata. 

Metadata is an object that defines settings, that can be passed onto your playlist through players. It is a dynamic value, that can be inserted into playlists. In order to define a metadata, you need to: 

- Open your account’s menu and click on the Metadata option
- Define an object, that will be passed onto the player as metadata
- Setup a player and set your desired playlist
- Attach your desired metadata in the player

In order for this metadata to be attached to a specific input field, we need to define metadata on it. For our current example with the q-cal_signageview_code, we would define the element like so:

````
"signageview_code": {
    "type": "string",
    "label": "Q-Cal SignageView Code",
    "metadata": "q-cal_signageview_code",
    "required": true,
    "order": 40
}
````

And in order to pass its value into the iframe, we need to use {{}} instead of the usual ${}:

````
"iframe_url": {
    "type": "string",
    "label": "URL",
    "required": false,
    "default": "https://app.q-cal.net/screen/{{example_view}}",
    "visible": false,
    "query_params": {},
}
````


**Beware**: you cannot pass metadata into an element, where the fixed property is set to true.

You can find more about this in the API docs: https://github.com/NordicScreen/Q-Play_Developer/wiki/App-Development