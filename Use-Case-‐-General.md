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

