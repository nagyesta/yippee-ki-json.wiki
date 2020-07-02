
## Functions, Suppliers and Predicates

Functions, Suppliers and Predicates rely on the implementation(s) of [FunctionRegistry](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/FunctionRegistry.java)
to instantiate them based on the definitions in the YML configuration file. These types had very strict rules (or limitations
even) in the first versions but these limitations are more relaxed now and certainly this is not the end of the road for these.

In these cases we need to differentiate between two cases: annotated and non-annotated. Please find more details of these below.

### When annotated

As of version `v1.2.x` the following input parameter types were available for injection for the parameters annotated with
the new annotation types introduced by this release. These new annotations provide better nullability support, more compact
and more descriptive way of marking parameter types, and flexible, automatic name resolution. 

#### [@ValueParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/ValueParam.java)

1. [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)
2. [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) >
    
#### [@MapParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/MapParam.java)

1. [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) >
2. [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) <  [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) > >
    
#### [@EmbedParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/EmbedParam.java)    
    
1. [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [RawConfigParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/raw/RawConfigParam.java) >
2. [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) <  [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) < [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [RawConfigParam](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/raw/RawConfigParam.java) > >
    
#### [~~@MethodParam~~](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/MethodParam.java)

These annotations became deprecated with the release of `v1.2.x` but are in theory suitable to support all of the options above.
Complete removal of this annotation can be expected in the `v1.3.x` release. 

## Any type: Functions, Suppliers, Predicates, Rules
 
### Non-annotated parameters injecting Spring beans

As one of the new features introduced in `v1.2.x` we can now mark classes later used as Spring beans as
[@Injectable](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/annotation/Injectable.java).
This annotation needs to be placed on the class of which the bean will be an instance of (not the interface, but the class
implementing it instead). The annotation itself defines which type we should look for when a parameter is evaluated before
injection. In case multiple beans of the same class would be present in the context, provided that Spring knows about
the fact that they are injected (the bean counts as injected with `@Injectable` as well, then we will look for a parameter
named the same way as the bean name or annotated with either [@Qualifier](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/beans/factory/annotation/Qualifier.html)
or [@Named](https://docs.oracle.com/javaee/6/api/javax/inject/Named.html) to specify the bean name.

The currently supported injectable beans are the following. 

1. [FunctionRegistryImpl](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/impl/FunctionRegistryImpl.java)
2. [JsonMapperImpl](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/parser/impl/JsonMapperImpl.java)
3. [DefaultHttpClient](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/http/impl/DefaultHttpClient.java)
4. [HttpConfig](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/entities/HttpConfig.java)
5. [SchemaStoreConfig](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/entities/SchemaStoreConfig.java)
6. [RunConfig](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/config/entities/RunConfig.java)
