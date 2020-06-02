Suppliers are really like magic: seemingly they can create things from thin air but there is always a parameter behind
this neat trick.

To implement a new supplier, you just need to spend a few minutes on doing the following simple steps:

1. Create a class for your supplier implementing the [Supplier](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html) interface
2. Create a constructor using only [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) typed parameters
3. Annotate your constructor with [@NamedSupplier](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/NamedSupplier.java)
4. Annotate all of your constructor parameters with [@MethodParam](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/MethodParam.java)
5. Implement the `get()` method defined by the interface.
6. Register your supplier using [FunctionRegistry#registerSupplierClass(Class)](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/FunctionRegistry.java#L49)
7. ...and we are done, you can go play with your new supplier!
