Functions are providing endless possibilities. You are at the right place if you want to get the most out of them.

To implement a new function, you need to take only a couple of simple steps. Please find them below:

1. Create a class for your function implementing the [Function](https://docs.oracle.com/javase/8/docs/api/java/util/function/Function.html) interface
2. Create a constructor using only the following parameter types as parameters
    1. [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)
    2. [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) >
    3. [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) >
    4. [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [RawConfigParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/raw/RawConfigParam.java) >
    5. [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) <  [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) > >
    6. [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) <  [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [RawConfigParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/raw/RawConfigParam.java) > >
    7. [FunctionRegistry](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/FunctionRegistry.java) (Do not annotate)
3. Annotate your constructor with [@NamedFunction](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/NamedFunction.java)
4. Annotate all of your constructor parameters with [@MethodParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/MethodParam.java)
5. Implement the `apply(T)` method coming form the interface.
6. Register your function using [FunctionRegistry#registerFunctionClass(Class)](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/FunctionRegistry.java#L56)
7. Make sure to add your function to the [#/definitions/functionTypes/definitions node of our JSON Schema](https://github.com/nagyesta/yippee-ki-json/blob/main/schema/yippee-ki-json_config_schema.json)
    1. Add a new definition similarly to the examples already in there
    2. Register the type function to the definition of the anyFunction definition by
        1. Adding the name to the enum containing all the names
        2. Adding a new object to the list similar to this:
        ```json
            {
              "if": {
                "properties": {
                  "name": {
                    "const": "stringDateAdd"
                  }
                }
              },
              "then": {
                "$ref": "#/definitions/functionTypes/definitions/functionStringDateAdd"
              }
            }
       ```
8. Profit!
