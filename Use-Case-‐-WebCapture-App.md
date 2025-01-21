# WebCapture App Use Cases

## Dealing with iframes

When the content to be captured is embedded in an iframe, the usual selectors and actions will probably have trouble executing. In order to solve this situation, use the “frame”: “#IFRAME_ID” step option. Example:

````
{
    "click": ["#button"],
    "frame": "iframe",
    "condition": "#button"
}
````

## Capturing big content/content outside of view

It happens quite often that the standard or user-defined dimensions are not enough in order to capture the desired content. It is also possible that some parts of the captured content are cut off or sometimes the desired content does not even reach the screen. For this you can set your dimensions to a very high number, such as in this example:

````
"settings": {
    "width": {
        "type": "string",
        "default": 3000,
        "visible": false,
        "fixed": true
    },
    "height": {
        "type": "string",
        "default": 9000,
        "visible": false,
        "fixed": true
    }
}
````

## Variable scopes

While some default variables, such as “height” and “width” are globally available, variables defined by us in the “script” part of the integration template using functions, like "getElementHeight” are not global. This means that in functions like this:


````
"script": {
    "default": {
        "steps": [
            {
                "function": "getElementHeight",
                "args": [".Page[aria-label='Side ${page}']"],
                "as": "elementHeight"
            },
        ]
    }
}
````

The elementHeight variable will not be accessible outside of the “script” scope. If you need to use your variable in other parts of your script, such as the “setup”, you can use the setGlobalVariable function.

````
{         
    "function": "setGlobalVariable",
    "args": ["${elementHeight}"],
    "as": "elementHeightGlobal",
}
````

Now you can define your screenshot’s height based on the elementHeightGlobal variable in your setup. You can read more about the “setGlobalVariable” function here: https://github.com/NordicScreen/Q-Play_Developer/wiki/WebAPI-scripts#setglobalvariable

## HTML xpath selectors

When regular HTML selectors are not enough, we can use xpath selectors to select the specific element we desire. They are very useful on websites, where the HTML structure contains multiple elements with the same classes without properties, that could make specific elements stand out in the DOM. In this case we can select the desired element as the nth instance of the elements containing a specific class. 

Example usage - getting the width of the 3rd occurance of the elements, that contain the class 'tile-body':

````
{
    "function": "getElementWidth",
    "args": ["xpath/(//div[contains(@class, 'tile-body')])[2]"]
}
````

xpath selectors start with the prefix 'xpath/' followed by the xpath selector.

