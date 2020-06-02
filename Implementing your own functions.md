Functions are providing endless possibilities. You are at the right place if you want to get the most out of them.

To implement a new function, you need to take only a couple of simple steps. Please find them below:

1. Create a class for your function implementing the [Function](https://docs.oracle.com/javase/8/docs/api/java/util/function/Function.html) interface
2. Create a constructor using only [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) typed parameters
3. Annotate your constructor with [@NamedFunction](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/NamedFunction.java)
4. Annotate all of your constructor parameters with [@MethodParam](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/MethodParam.java)
5. Implement the `apply(T)` method coming form the interface.
6. Register your function using [FunctionRegistry#registerFunctionClass(Class)](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/FunctionRegistry.java#L56)
7. Profit!
