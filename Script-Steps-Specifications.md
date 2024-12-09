# Script Steps Specifications

## The step stucture

Each script steps are structured as the following:

```
{
    function: string;
    args?: Array<unknown>;
    condition?: IntegrationScriptCondition;
    as?: string;
    frame?: string;
    order: number;
}
```

- The `function` value defines which function the step is invoking.
    - See the [WebAPI Script Functions](https://github.com/NordicScreen/Q-Play_Developer/wiki/WebAPI-scripts#function-specifications) for WebAPI type.
    - See the [WebCapture Script Functions](https://github.com/NordicScreen/Q-Play_Developer/wiki/WebCapture-scripts#function-specifications) for WebCapture type.
- The `args` array should contain the function arguments.
- If the `condition` fails, the step will be skipped. See [Step conditions]
- If `as` is set, the return value of the function will be stored in this scope variable (overwriting).
- The selector for the iframe in which the function should operate.
- The `order` defines the order in which the steps are executed. Avoiding having duplicate values is not required, but recommended.

## The step `condition`

A condition has 1-3 arguments:

    ```
    condition: {
        value: string;
        operator?: "!" | "!=" | "=" | "==" | ">" | "<" | ">=" | "<=" | "elementExists" | "elementNotExists" | "isNumeric" | "notNumeric";
        compare?: string;
    }
    ```
Where:

- `value` is the property for the condition.
- If the `operator` is executed on the `value` and `compare`,
    - The `elementExists` operator will work by checking if the selector in `value` exists on the page or frame.
    - The `elementNotExists` operator will work by checking if the selector in `value` does _NOT_ exists on the page or frame.
    - The `isNumeric` operator will work by checking if the `value` is numeric.
    - The `notNumeric` operator will work by checking if the `value` is _NOT_ numeric.
