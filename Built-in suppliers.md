This page contains the bundled Suppliers implementations we offer.

## How to use this document...

Each supplier has only one purpose: supplies an output value. Even though they don't have parameters runtime, we still
need to tell them what they need to supply when they are called. This means that we must use some input parameters most
likely to control this.

Each supplier has a **version** when it was added to the app, a **class** implementing them, a **name** they are 
registered with, an **output type**, a **parameter** list defining how they can be configured, a **description** stating
what they are supposed to do, and we will show an **example configuration** as well.

### Static JSON supplier

**Name:** `staticJson`

**Class:** [StaticJsonSupplier](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/supplier/StaticJsonSupplier.java)

**Since version:** 1.1.0

**Output type:** Object

**Parameters**

| Name        | Type     | Description                                                                 |
| ----------- | -------- | --------------------------------------------------------------------------- |
| `value`     | `String` | The static JSON value we want to supply every time our supplier is called.  |

**Description**

This supplier allows us to supply more complex objects using a JSON representation for configuration.  

**Example configuration**

```yaml
name: "add"
path: "$.accounts[*]"
params:
  key: # this is the node defining the first supplier
    name: "staticString"
    value: "address"
  value: # this is the node defining the second supplier
    name: "staticJson"
    value: '{"home":"123 Main street, SomeCity"}'
```

This example will return "address" whenever the first supplier is called and an Object containing the "home" key (and the 
address assigned to it) when the second.

### Static String supplier

**Name:** `staticString`

**Class:** [StaticStringSupplier](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/supplier/StaticStringSupplier.java)

**Since version:** 1.0.0

**Output type:** String

**Parameters**

| Name        | Type     | Description                                                            |
| ----------- | -------- | ---------------------------------------------------------------------- |
| `value`     | `String` | The static value we want to supply every time our supplier is called.  |

**Description**

This supplier is essentially a fancy way of using a String literal. Whatever value you add to the config, it will be
returned as is.  

**Example configuration**

```yaml
name: "add"
path: "$.accounts[*]"
params:
  key: # this is the node defining the first supplier
    name: "staticString"
    value: "processed"
  value: # this is the node defining the second supplier
    name: "staticString"
    value: "true"
```

This example will return "processed" whenever the first supplier is called and "true" when the second.