Predicates are the ultimate decision-makers. They can test whatever logical expression you configure them to test based
on the input you throw at them.

Please check out the following list of simple steps to implement a new predicate:

1. Create a class for your predicate implementing the [Predicate](https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html) interface
2. Create a constructor using only [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) typed parameters
3. Annotate your constructor with [@NamedPredicate](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/NamedPredicate.java)
4. Annotate all of your constructor parameters with [@MethodParam](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/MethodParam.java)
5. Implement the `test(T)` method defined by the interface.
6. Register your predicate using [FunctionRegistry#registerPredicateClass(Class)](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/FunctionRegistry.java#L63)
7. Let's put it to the test (pun intended)!
