## Parameters

Each rule absolutely needs two parameters (alongside the name of the rule) and can have additional parameters on top of those at
the discretion of the implementation.

### The standard parameters

| Name       | Type                           | Meaning                                 |
| ---------- | ------------------------------ | --------------------------------------- |
| `order`    | `Integer`                      | The order of the rule in the rule list. |
| `jsonPath` | `com.jayway.jsonpath.JsonPath` | The path the rule should apply to.      |

### Additional parameters

Additional parameters are either stored in the `param` map of the [RawJsonRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/raw/RawJsonRule.java)
or can be using one of the [supported](https://github.com/nagyesta/yippee-ki-json/wiki/Injectable-parameter-types) parameter
types as described here.

The interface all the Rules must implement is called [JsonRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/JsonRule.java).

## Getting started

If you can't seem to find the rule that fits your needs, you can always implement your own rule by doing the simple
steps below.

1. Create a class implementing the `JsonRule` interface or feel free to extend [AbstractJsonRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/AbstractJsonRule.java)
for a bit of convenience.
2. Define a constructor with using only [RawJsonRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/raw/RawJsonRule.java)
and the [supported](https://github.com/nagyesta/yippee-ki-json/wiki/Injectable-parameter-types) parameter if needed.
3. Annotate it with [@NamedRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/NamedRule.java)
adding a unique name for your rule.
4. In your constructor, figure out how to convert the input parameters you need.
5. Implement the abstract methods coming form the interface/super class.
6. Register your rule using [JsonRuleRegistry#registerRuleClass(Class)](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/JsonRuleRegistry.java#L25)
7. Add your rule to the [#/definitions/ruleTypes/definitions node of our JSON Schema](https://github.com/nagyesta/yippee-ki-json/blob/main/schema/yippee-ki-json_config_schema.json)
8. Make sure to add it to the generic [#/definitions/ruleTypes/definitions/anyRule](https://github.com/nagyesta/yippee-ki-json/blob/main/schema/yippee-ki-json_config_schema.json) type as well
9. Yippee-Ki-Yay you made it! You can start using your new rule.