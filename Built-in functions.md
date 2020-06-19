This page lists all the existing Function implementations we ship with the app.

## How to use this document...

Each function does one simple thing, generate an output vale by applying the function to an input value.
To implement this, we can use some configuration parameters affecting the function behavior. These parameters are listed
under the configuration map of that belongs to the function under the `params` object defined for the rule which will
use the function during the transformation.

Each function has a **version** when it was added to the app, a **class** implementing them, a **name** they are 
registered with, an **input type**, an **output type**, a **parameter** list defining how they can be configured, a **description** stating what they are
supposed to do, and we will show an **example configuration** as well.

## Function implementations

### Change case function

**Name:** `changeCase`

**Class:** [ChangeCaseFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/ChangeCaseFunction.java)

**Since version:** 1.1.0

**Input type:** String

**Output type:** String

**Parameters**

| Name   | Type     | Description                               |
| ------ | -------- | ----------------------------------------- |
| `to`   | `String` | The name of the case we want to use. [See](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/ChangeCaseFunction.java#L42-L58)  |

**Description**

This function takes the input value and changes the case as defined by the "to" parameter.  

**Example configuration**

```yaml
name: "replace"
path: "$.accounts[*].firstName"
params:
  stringFunction: # this is the node defining our function
    name: "changeCase"
    to: "CAPITALIZED"
  predicate:
    name: "notNull"
```

This example will convert the value of the "firstName" node to a capitalized format.

### Clone key function

**Name:** `cloneKey`

**Class:** [CloneKeyFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/CloneKeyFunction.java)

**Since version:** 1.1.0

**Input type:** Map<String, Object>

**Output type:** Map<String, Object>

**Parameters**

| Name   | Type     | Description                               |
| ------ | -------- | ----------------------------------------- |
| `from` | `String` | The name of the key we need to duplicate. |
| `to`   | `String` | The name of the destination key.          |

**Description**

This function takes the input value as a Map and puts the value assigned to the "from" key using the "to" key.  

**Example configuration**

```yaml
name: "replaceMap"
path: "$.accounts[*]"
params:
  mapFunction: # this is the node defining our function
    name: "cloneKey"
    from: "billingAddress"
    to: "shippingAddress"
  predicate:
    name: "notNull"
```

This example will add a "shippingAddress" node with the same value as the "billingAddress".

### Decimal add function

**Name:** `add`

**Class:** [DecimalAddFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/DecimalAddFunction.java)

**Since version:** 1.1.0

**Input type:** BigDecimal

**Output type:** BigDecimal

**Parameters**

| Name      | Type         | Description                                                      |
| --------- | ------------ | ---------------------------------------------------------------- |
| `operand` | `BigDecimal` | Second operand of the calculation.                               |
| `scale`   | `Integer`    | The number of digits we want to keep right of the decimal point. |  

**Description**

This function adds the value provided as "operand" to the input value then adjusts the "scale" as defined.  

**Example configuration**

```yaml
name: "calculate"
path: "$.accounts..number"
params:
  numberFunction: # this is the node defining our function
    name: "add"
    operand: 6
    scale: 1
  predicate:
    name: "anyString"
```

This example will add 6 to the value of the matching node then keeps 1 digit from the decimal part.

### Decimal divide function

**Name:** `divide`

**Class:** [DecimalDivideFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/DecimalDivideFunction.java)

**Since version:** 1.1.0

**Input type:** BigDecimal

**Output type:** BigDecimal

**Parameters**

| Name      | Type         | Description                                                      |
| --------- | ------------ | ---------------------------------------------------------------- |
| `operand` | `BigDecimal` | Second operand of the calculation.                               |
| `scale`   | `Integer`    | The number of digits we want to keep right of the decimal point. |  

**Description**

This function divides the input value with the value provided as "operand", then adjusts the "scale" as defined.  

**Example configuration**

```yaml
name: "calculate"
path: "$.accounts..number"
params:
  numberFunction: # this is the node defining our function
    name: "divide"
    operand: 6
    scale: 1
  predicate:
    name: "anyString"
```

This example will divide the value of the matching node by 6 then keeps 1 digit from the decimal part.

### Decimal multiply function

**Name:** `multiply`

**Class:** [DecimalMultiplyFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/DecimalMultiplyFunction.java)

**Since version:** 1.1.0

**Input type:** BigDecimal

**Output type:** BigDecimal

**Parameters**

| Name      | Type         | Description                                                      |
| --------- | ------------ | ---------------------------------------------------------------- |
| `operand` | `BigDecimal` | Second operand of the calculation.                               |
| `scale`   | `Integer`    | The number of digits we want to keep right of the decimal point. |  

**Description**

This function multiplies the input value with the value provided as "operand", then adjusts the "scale" as defined.  

**Example configuration**

```yaml
name: "calculate"
path: "$.accounts..number"
params:
  numberFunction: # this is the node defining our function
    name: "multiply"
    operand: 6
    scale: 1
  predicate:
    name: "anyString"
```

This example will multiply the value of the matching node with 6 then keeps 1 digit from the decimal part.

### Decimal subtract function

**Name:** `subtract`

**Class:** [DecimalSubtractFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/DecimalSubtractFunction.java)

**Since version:** 1.1.0

**Input type:** BigDecimal

**Output type:** BigDecimal

**Parameters**

| Name      | Type         | Description                                                      |
| --------- | ------------ | ---------------------------------------------------------------- |
| `operand` | `BigDecimal` | Second operand of the calculation.                               |
| `scale`   | `Integer`    | The number of digits we want to keep right of the decimal point. |  

**Description**

This function subtracts the value provided as "operand" from the input value then adjusts the "scale" as defined.  

**Example configuration**

```yaml
name: "calculate"
path: "$.accounts..number"
params:
  numberFunction: # this is the node defining our function
    name: "subtract"
    operand: 6
    scale: 1
  predicate:
    name: "anyString"
```

This example will subtract 6 from the value of the matching node then keeps 1 digit from the decimal part.

### Epoch millis date add function

**Name:** `epochMillisDateAdd`

**Class:** [EpochMilliDateAddFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/EpochMilliDateAddFunction.java)

**Since version:** 1.1.0

**Input type:** BigDecimal

**Output type:** BigDecimal

**Parameters**

| Name        | Type      | Description                                                 |
| ----------- | --------- | ----------------------------------------------------------- |
| `amount`    | `Integer` | The amount of time units we need to add to the date time.   |
| `unit`      | `String`  | The time unit we want to use to interpret the amount. [See](https://docs.oracle.com/javase/8/docs/api/java/time/temporal/ChronoUnit.html)   |  

**Description**

This function parses the input value as a date time using the assumption that the number is representing an instant
using the epoch millis approach, then adds the necessary "amount" of time "unit"s before converting it back the same
way.  

**Example configuration**

```yaml
name: "calculate"
path: "$.accounts..expiresOn"
params:
  numberFunction: # this is the node defining our function
    name: "epochMillisDateAdd"
    amount: 6
    unit: "MONTHS"
  predicate:
    name: "anyString"
```

This example will adjust the value in the expiresOn field with adding 6 months.

### Literal replace function

**Name:** `replace`

**Class:** [LiteralReplaceFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/LiteralReplaceFunction.java)

**Since version:** 1.1.0

**Input type:** String

**Output type:** String

**Parameters**

| Name      | Type     | Description                                    |
| --------- | -------- | ---------------------------------------------- |
| `find`    | `String` | A literal we need to find in the input String. |
| `replace` | `String` | The replacement we need to use.                |

**Description**

This function takes the input value, attempts to replace all occurrences of the "find" value with the "replace" value.  

**Example configuration**

```yaml
name: "replace"
path: "$.accounts..firstName"
params:
  stringFunction: # this is the node defining our function
    name: "regex"
    find: "Joe"
    replace: "Joseph"
  predicate:
    name: "anyString"
```

This example will try to replace all "Joe" occurrences with "Joseph" in the matching firstName field values.

### RegEx replace function

**Name:** `regex`

**Class:** [RegexReplaceFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/RegexReplaceFunction.java)

**Since version:** 1.0.0

**Input type:** String

**Output type:** String

**Parameters**

| Name          | Type     | Description                                                                                            |
| ------------- | -------- | ------------------------------------------------------------------------------------------------------ |
| `pattern`     | `String` | A regex pattern that will be matched against the input, capturing certain named groups for later use.  |
| `replacement` | `String` | Defines how the captured groups should be used to piece together the output value using EL-like syntax |

**Description**

This function takes the input value, attempts to match the pre-defined pattern and capture the values of the named
capturing groups. Then using the replacement format it tries to resolve all EL-like placeholders using the captured
values form the previous step and returns the result.  

**Example configuration**

```yaml
name: "replace"
path: "$.accounts..lastName"
params:
  stringFunction: # this is the node defining the regex function
    name: "regex"
    pattern: (?<firstName>[A-Za-z\-]+) (?<lastName>[A-Za-z\-]+)
    replacement: "${lastName}"
  predicate:
    name: "anyString"
```

This example will try to match against two "words" using only letters and dashes, separated by a single space. The
replacement format tells the function to keep only the second word and throw away the first.

### String date add function

**Name:** `stringDateAdd`

**Class:** [StringDateAddFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/function/StringDateAddFunction.java)

**Since version:** 1.1.0

**Input type:** String

**Output type:** String

**Parameters**

| Name        | Type      | Description                                                 |
| ----------- | --------- | ----------------------------------------------------------- |
| `formatter` | `String`  | The format String we need to use for date time parsing. [See](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/format/DateTimeFormatter.html) |
| `amount`    | `Integer` | The amount of time units we need to add to the date time.   |
| `unit`      | `String`  | The time unit we want to use to interpret the amount. [See](https://docs.oracle.com/javase/8/docs/api/java/time/temporal/ChronoUnit.html)   |  

**Description**

This function parses the input value using the "formatter" pattern, then adds the necessary "amount" of time "unit"s
before formatting it using the same pattern.  

**Example configuration**

```yaml
name: "replace"
path: "$.accounts..expiresOn"
params:
  stringFunction: # this is the node defining our function
    name: "stringDateAdd"
    formatter: "yyyy-MM-dd"
    amount: 6
    unit: "MONTHS"
  predicate:
    name: "anyString"
```

This example will adjust the value in the expiresOn field with adding 6 months.
