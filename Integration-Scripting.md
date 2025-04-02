# Integration Scripting

Integrtion scripts consists of an ordered sequence of steps to be executed.

## Script step stucture

Each script steps are structured as the following:

```
{
    function: <string>
    args?: <array>
    condition?: <object>
    on_error?: <object>
    as?: <string>
    frame?: <string>
    order: <number>
}
```

- The `function` value defines which function the step is invoking (See the [Script functions](#script-functions)).
- The `args` array should contain the function arguments.
- If the `condition` fails, the step will be skipped. See [Step conditions]
- The `on_error` allows for a simple error handling for the function (See the [Error handling](#function-error-handling)).
- If `as` is set, the return value of the function will be stored in this scope variable (overwriting).
- The selector for the iframe in which the function should operate.
- The `order` defines the order in which the steps are executed. Avoiding having duplicate values is not required, but recommended.

## The step `condition`

A condition has 1-3 arguments:

    ```
    condition: {
        value: <string>
        operator?: <"!" | "!=" | "=" | "==" | ">" | "<" | ">=" | "<=" | "elementExists" | "elementNotExists" | "isNumeric" | "notNumeric">
        compare?: <string>
    }
    ```
Where:

- `value` is the property for the condition.
- If the `operator` is executed on the `value` and `compare`,
    - The `elementExists` operator will work by checking if the selector in `value` exists on the page or frame.
    - The `elementNotExists` operator will work by checking if the selector in `value` does _NOT_ exists on the page or frame.
    - The `isNumeric` operator will work by checking if the `value` is numeric.
    - The `notNumeric` operator will work by checking if the `value` is _NOT_ numeric.

## Function `error-handling`

Each script steps are structured as the following:

```
on_error: {
    handle: <"ignore" | "retry">
    count?: <numberOfRetries>
    delay?: <delayInMilliseconds>
}
```
Where:

- `handle` defines if error should be ignored or retired.
- `count` sets the number of retries to try before propagating the error.
- `delay` sets an amount of milliseconds to wait between retries.

## Script functions

The function part of a script step decides which function or operation to execute.

### Basic functions

There is a set of general purpose functions available to use in the script steps.

A list of functions can be found at the [Basic Script Functions](https://github.com/NordicScreen/Q-Play_Developer/wiki/Basic-Script-Functions) section.

### Browser functions

A set of browser functions is also available, 

Keep in mind that browser functions must be prefixed with `browser:` in scripts and the browser must be managed by the developer.

This means that the `browser:open` must be executed to open the browser, and `browser:close` must be executed to close the browser.

A list of browser functions can be found at the [Browser Script Functions](https://github.com/NordicScreen/Q-Play_Developer/wiki/Browser-Script-Functions) section.

### Macro functions

Macro functions can be defined either in the `Template Version` or in the `Script Template`'s setup section.

A macro function is simular to scripts and consist of a named set of script steps. This function can be invoked from the main script by prefixing the name with `exec:<macro-name>`.

A macro function can return a value or data by using the `setResult` function, which then can be set as a variable with the `as` prioerty of the script step.

**Macros also have the unique feature of being able to loop.**

By defining the property `loop` on the script step, it is possible to execute a macro for each item in an array.

Example if you have defined a macro to extract data from an item:
```
{
    "function": "exec:extractItem",
    "args": [],
    "loop": "${response.results}",
    "as": "result",
    "order": 50
},
```
In the example, the macro function will be executed for each item in the `${response.results}` array. The `result` will become an array of results from the macro function.
