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

### RegEx based replace

**Name:** `regex`

**Class:** [RegexReplaceFunction](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/function/RegexReplaceFunction.java)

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