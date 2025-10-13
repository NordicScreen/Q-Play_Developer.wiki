# Integration Scripting

Integration scripts consist of an ordered sequence of steps to be executed by the Q-Play platform. These scripts can generate resources (images or data) that are consumed by Q-Play applications.

## Script step structure

Each script step is structured as follows:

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
- If the `condition` fails, the step will be skipped. See [Step conditions](#the-step-condition).
- The `on_error` allows for simple error handling for the function (See the [Error handling](#function-error-handling)).
- If `as` is set, the return value of the function will be stored in this scope variable (overwriting any existing value).
- The `frame` property specifies the selector for the iframe in which the function should operate.
- The `order` defines the order in which the steps are executed. Avoiding duplicate values is not required, but recommended for clarity.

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

- `value` is the property or variable to evaluate in the condition.
- `operator` defines the comparison operation to perform:
    - `elementExists`: Checks if the selector in `value` exists on the page or frame
    - `elementNotExists`: Checks if the selector in `value` does NOT exist on the page or frame
    - `isNumeric`: Checks if the `value` is numeric
    - `notNumeric`: Checks if the `value` is NOT numeric
    - `=`, `==`: Equality comparison with `compare` value
    - `!=`, `!`: Inequality comparison with `compare` value
    - `>`, `<`, `>=`, `<=`: Numeric comparison with `compare` value
- `compare` is the value to compare against (used with comparison operators)

## Function error handling

Error handling for script steps is configured as follows:

```
on_error: {
    handle: <"ignore" | "retry">
    count?: <numberOfRetries>
    delay?: <delayInMilliseconds>
}
```
Where:

- `handle` defines if the error should be ignored or retried.
- `count` sets the number of retries to attempt before propagating the error.
- `delay` sets the amount of milliseconds to wait between retries.

## Script functions

The function part of a script step decides which function or operation to execute.

### Basic functions

There is a set of general purpose functions available to use in the script steps.

A list of functions can be found at the [Basic Script Functions](https://github.com/NordicScreen/Q-Play_Developer/wiki/Basic-Script-Functions) section.

### Browser functions

A comprehensive set of browser automation functions is available for integration scripts.

Keep in mind that browser functions must be prefixed with `browser:` in scripts and the browser lifecycle must be managed by the developer.

This means that `browser:open` must be executed to open the browser, and `browser:close` must be executed to close the browser.

A complete list of browser functions can be found in the [Browser Script Functions](https://github.com/NordicScreen/Q-Play_Developer/wiki/Browser-Script-Functions) section.

### Macro functions

Macro functions can be defined either in the `Template Version` or in the `Script Template`'s setup section.

A macro function is similar to scripts and consists of a named set of script steps. This function can be invoked from the main script by prefixing the name with `exec:<macro-name>`.

A macro function can return a value or data by using the `setResult` function, which then can be stored as a variable with the `as` property of the script step.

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
