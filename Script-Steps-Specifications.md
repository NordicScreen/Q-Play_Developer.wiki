# Script Steps Specifications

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
    - See the [WebAPI Script Functions](./FUNCTIONS_API.md) for WebAPI type.
    - See the [WebCapture Script Functions](./FUNCTIONS_WC.md) for WebCapture type.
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
        operator?: "!" | "!=" | "=" | "==" | ">" | "<" | ">=" | "<=" | "elementExists";
        compare?: string;
    }
    ```
Where:

- `value` is the property for the condition.
- If the `operator` is executed on the `value` and `compare`,
    - The `elementExists` operator will work by checking if the selector in `compare` exists on the page or frame.
