# Basic Script Functions

- [`sendRequest`](#sendRequest)
- [`sendSoapRequest`](#sendSoapRequest)
- [`sleep`](#sleep)
- [`createObject`](#createobject)
- [`mathSum`](#mathsum)
- [`mathSubtract`](#mathsubtract)
- [`mathMultiply`](#mathmultiply)
- [`mathDivide`](#mathdivide)
- [`setVariable`](#setvariable)
- [`setGlobalVariable`](#setglobalvariable)
- [`setResult`](#setResult)
- [`logVariableType`](#logVariableType)
- [`logVariable`](#logVariable)
- [`setImageResource`](#setImageResource)
- [`setDataResource`](#setDataResource)
- [`triggerError`](#triggerError)
- [`getDate`](#getDate)

### `sendRequest`

Send a HTTP(S) request to an API endpoint.

- Required number of args: 1
- Return: object
- Usage:
    ```
    {
        "function": "sendRequest",
        "args": [
            "<URL>"                                 # [Required] URL to send the request to.
            {                                       # [Optional] Options array.
                "method": <httpMethod>              # [Optional] HTTP Method (eg. get, post, etc).
                "headers": {}                       # [Optional] Headers to send, in key-value pairs.
                "params": {}                        # [Optional] Query parameters to add to the URL.
                "content": {}                       # [Optional] Content to send.
                "certificate": {                    # [Optional] Request timeout.
                    "cert": "<text>"                # [Required] Certificate (PEM).
                    "key": "<text>"                 # [Optional] Private key (PEM).
                    "passphrase": "<string>"        # [Optional] Private key passphrase.
                    "ca": "<text>"                  # [Optional] Custom certificate authority (CA).
                }
                "timeout": <timeoutInMilliseconds>  # [Optional] Request timeout.
            }
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```

### `sendSoapRequest`

Send a HTTP(S) SOAP request to an API endpoint.

- Required number of args: 3
- Return: object
- Usage:
    ```
    {
        "function": "sendSoapRequest",
        "args": [
            "<URL>"                                 # [Required] URL to send the request to.
            "<endpoint>"                            # [Required] SOAP endpoint.
            "<SOAPmethod>"                          # [Required] SOAP method.
            {                                       # [Optional] Options array.
                "method": <httpMethod>              # [Optional] HTTP Method (eg. get, post, etc).
                "headers": {}                       # [Optional] Headers to send, in key-value pairs.
                "params": {}                        # [Optional] Query parameters to add to the URL.
                "content": {}                       # [Optional] Content to send.
                "certificate": {                    # [Optional] Request timeout.
                    "cert": "<text>"                # [Required] Certificate (PEM).
                    "key": "<text>"                 # [Optional] Private key (PEM).
                    "passphrase": "<string>"        # [Optional] Private key passphrase.
                    "ca": "<text>"                  # [Optional] Custom certificate authority (CA).
                }
                "timeout": <timeoutInMilliseconds>  # [Optional] Request timeout.
            }
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```

### `sleep`

Pauses the script for a given duration (milliseconds).

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "sleep",
        "args": [
            <timeoutInMilliseconds> # [Required] Number of milliseconds to sleep.
        ],
        "order": <order>
    }
    ```
- Example (wait for 5 seconds):
    ```
    {
        "function": "sleep",
        "args": [
            5000
        ],
        "order": 10
    }
    ```

### `createObject`

Create an object and store it in a scope variable.

- Required number of args: 0
- Return: number
- Usage:
    ```
    {
        "function": "createObject",
        "args": [
            {} # [Optional] An object with properties, empty object will be created if omitted.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "createObject",
        "args": [
            { "value": 123 }
        ],
        "as": "myObject",
        "order": 10
    }
    ```

### `mathSum`

Summarize two numbers.

- Required number of args: 2
- Return: number
- Usage:
    ```
    {
        "function": "mathSum",
        "args": [
            "<number>" # [Required] First number.
            "<number>" # [Required] Second number.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "mathSum",
        "args": [
            "${variable.name}",
            100
        ],
        "as": "calcResult",
        "order": 10
    }
    ```

### `mathSubtract`

Subtracts two numbers.

- Required number of args: 2
- Return: number
- Usage:
    ```
    {
        "function": "mathSubtract",
        "args": [
            "<number>" # [Required] First number.
            "<number>" # [Required] Second number.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "mathSubtract",
        "args": [
            "${variable.name}",
            100
        ],
        "as": "calcResult",
        "order": 10
    }
    ```

### `mathMultiply`

Multiply two numbers.

- Required number of args: 2
- Return: number
- Usage:
    ```
    {
        "function": "mathMultiply",
        "args": [
            "<number>" # [Required] First number.
            "<number>" # [Required] Second number.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "mathMultiply",
        "args": [
            "${variable.name}",
            100
        ],
        "as": "calcResult",
        "order": 10
    }
    ```

### `mathDivide`

Divides two numbers.

- Required number of args: 2
- Return: number
- Usage:
    ```
    {
        "function": "mathDivide",
        "args": [
            "<number>", # [Required] First number.
            "<number>"  # [Required] Second number.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "mathDivide",
        "args": [
            "${variable.name}",
            100
        ],
        "as": "calcResult",
        "order": 10
    }
    ```

### `setVariable`

Assigns a value to a scope variable.

- Required number of args: 1
- Return: unknown
- Usage:
    ```
    {
        "function": "setVariable",
        "args": [
            "<value>" # [Required] The value to be set.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "setVariable",
        "args": [
            "new value"
        ],
        "as": "myVariable",
        "order": 10
    }

### `setGlobalVariable`

Assigns a value to a global variable.

- Required number of args: 1
- Return: unknown
- Usage:
    ```
    {
        "function": "setGlobalVariable",
        "args": [
            "<value>" # [Required] The value to be set.
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "setGlobalVariable",
        "args": [
            "new value"
        ],
        "as": "myVariable",
        "order": 10
    }

### `setResult`

Set result, used as return type of macros and live script resources.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "setResult",
        "args": [
            "<value>" # [Required] The value to return.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "setResult",
        "args": [
            "${response.data}$"
        ],
        "order": 10
    }

### `logVariableType`

Log the type of a variable to the script log.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "logVariableType",
        "args": [
            "<value>" # [Required] The variable which type to log.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "logVariableType",
        "args": [
            "${variable}$"
        ],
        "order": 10
    }

### `logVariable`

Log the type of a variable to the script log.

- Required number of args: 1
- Return: none
- Usage:
    ```
    {
        "function": "logVariable",
        "args": [
            "<value>" # [Required] The variable to log.
        ],
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "logVariable",
        "args": [
            "${variable}$"
        ],
        "order": 10
    }

### `setImageResource`

Set integration image resource from previously downloaded or generated image.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "<resource>"       # [Required] The integration resource identifier.
        "<imageVariable>"  # [Required] The downloaded or generated image.
    }
    ```

See [Integration script setup
](https://github.com/NordicScreen/Q-Play_Developer/wiki/Integration-Template#integration-script-setup).

### `setDataResource`

Set integration data resource from previously fetched data.

- Required number of args: 2
- Return: none
- Usage:
    ```
    {
        "<resource>"       # [Required] The integration resource identifier.
        "<dataVariable>"   # [Required] The fetched data.
    }
    ```

See [Integration script setup
](https://github.com/NordicScreen/Q-Play_Developer/wiki/Integration-Template#integration-script-setup).

### `triggerError`

Triggers a script error, used with conditions.

- Required number of args: 0
- Return: none
- Usage:
    ```
    {
        "function": "triggerError",
        "args": [
            "<message>" # [Optional] Error message.
        ],
        "condition": { ... },
        "order": <order>
    }
    ```
- Example:
    ```
    {
        "function": "triggerError",
        "args": [
            "Variable is not numeric"
        ],
        "condition": {
            "value": "${variable}",
            "operator": "isNumeric"
        },
        "order": 10
    }


### `getDate`

Returns a formatted date string relative to today.

- Required number of args: 0
- Return: string (formatted date)
- Usage:
    ```
    {
        "function": "getDate",
        "args": [
            <daysOffset>,  # [Optional] Number of days to add to today. Default: 0. Negative values go back in time.
            "<format>",    # [Optional] Date format. Default: "YYYY-MM-DD". Supported: "YYYY-MM-DD", "DD-MM-YYYY", "MM-DD-YYYY".
            "<timezone>"   # [Optional] IANA timezone. Default: server time. Example: "Europe/Copenhagen".
        ],
        "as": "<variableName>",
        "order": <order>
    }
    ```
- Example (get today's date in Danish format):
    ```
    {
        "function": "getDate",
        "args": [
            0,
            "DD-MM-YYYY",
            "Europe/Copenhagen"
        ],
        "as": "startDate",
        "order": 10
    }
    ```
- Example (get date 60 days from now):
    ```
    {
        "function": "getDate",
        "args": [
            60,
            "DD-MM-YYYY",
            "Europe/Copenhagen"
        ],
        "as": "endDate",
        "order": 20
    }
    ```
- Example (get date 7 days ago):
    ```
    {
        "function": "getDate",
        "args": [
            -7,
            "YYYY-MM-DD"
        ],
        "as": "pastDate",
        "order": 10
    }
    ```
- Example (typical booking integration - fetch events for the next 30 days):
    ```
    [
        {
            "function": "getDate",
            "args": [0, "DD-MM-YYYY", "Europe/Copenhagen"],
            "as": "startDate",
            "order": 10
        },
        {
            "function": "getDate",
            "args": [30, "DD-MM-YYYY", "Europe/Copenhagen"],
            "as": "endDate",
            "order": 20
        },
        {
            "function": "sendRequest",
            "args": [
                "${api_url}?from=${startDate}&to=${endDate}",
                { "method": "get", "headers": { "Authorization": "Bearer ${api_key}" } }
            ],
            "as": "response",
            "order": 30
        },
        {
            "function": "setDataResource",
            "args": ["events", "${response}"],
            "order": 40
        }
    ]
    ```
