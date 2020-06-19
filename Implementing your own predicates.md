Predicates are the ultimate decision-makers. They can test whatever logical expression you configure them to test based
on the input you throw at them.

Please check out the following list of simple steps to implement a new predicate:

1. Create a class for your predicate implementing the [Predicate](https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html) interface using [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html) as type parameter
2. Create a constructor using only the following parameter types as parameters
    1. [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)
    2. [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) >
    3. [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) >
    4. [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [RawConfigParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/raw/RawConfigParam.java) >
    5. [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) <  [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) > >
    6. [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) <  [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [RawConfigParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/raw/RawConfigParam.java) > >
    7. [FunctionRegistry](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/FunctionRegistry.java) (Do not annotate)
3. Annotate your constructor with [@NamedPredicate](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/NamedPredicate.java)
4. Annotate all of your constructor parameters with [@MethodParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/MethodParam.java)
5. Implement the `test(Object)` method defined by the interface. The implementation should make some type checks as conversion is not always possible despite the best of our intentions.
6. Register your predicate using [FunctionRegistry#registerPredicateClass(Class)](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/FunctionRegistry.java#L63)
7. Make sure to add your predicate to the [#/definitions/predicateTypes/definitions node of our JSON Schema](https://github.com/nagyesta/yippee-ki-json/blob/main/schema/yippee-ki-json_config_schema.json)
    1. Add a new definition similarly to the examples already in there
    2. Register the type predicate to the definition of the anyPredicate definition by
        1. Adding the name to the enum containing all the names
        2. Adding a new object to the list similar to this:
        ```json
            {
              "if": {
                "properties": {
                  "name": {
                    "const": "allMatch"
                  }
                }
              },
              "then": {
                "$ref": "#/definitions/predicateTypes/definitions/predicateAllMatch"
              }
            }
       ```
8. Let's put it to the test (pun intended)!
