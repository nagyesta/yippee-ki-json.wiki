This page lists all the existing rule implementations we have to offer.

## How to use this document...

Each rule has two mandatory parameters and can have additional parameters on top of those at the discretion of the
implementation. We will detail only the additional parameters at the specific rules to avoid copy-pasting the basics.

The mandatory configuration parameters are:

| Parameter | Example       | Description                                                                  |
| --------- | ------------- | ---------------------------------------------------------------------------- |
| `name`    | `rule-name`   | The name used when the rule is registered.                                   |
| `path`    | `$.json.path` | The path used to find out which parts of the JSON are in scope for the rule. |

The optional parameters are defined under the `param` object.

Each rule has a **version** when it was added to the app, a **class** implementing them, a **name** they are registered
with, a **parameter** list defining how they can be configured, a **description** stating what they are supposed to do,
and we will show an **example configuration** as well.

## Rule implementations

### Add

**Name:** `add`

**Class:** [JsonAddRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonAddRule.java)

**Since version:** 1.0.0

**Parameters**

| Name    | Type               | Description                                                                                    |
| ------- | ------------------ | ---------------------------------------------------------------------------------------------- |
| `key`   | `Supplier<String>` | Provides the name of the key we want to add under the node matching the JSON Path of the rule. |
| `value` | `Supplier<Object>` | Provides the value we want to assign to the new key inserted by this rule.                     |

**Description**

This rule adds a new key under the JSON Node matching the JSON Path of the rule. Therefore, it is necessary to define
the JSON Path in a way that is locating an object types node. The key of the new child is provided by the key Supplier,
the value assigned to it is supplied by the value Supplier.

**Example configuration**

```yaml
name: "add"
path: "$.accounts[*]"
params:
  key:
    name: "staticString"
    value: "processed"
  value:
    name: "staticString"
    value: "true"
```

Applying this would turn this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe"
    },
    {
      "id": 2,
      "name": "Jane Doe"
    }
  ]
}
```

into this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe",
      "processed": "true"
    },
    {
      "id": 2,
      "name": "Jane Doe",
      "processed": "true"
    }
  ]
}
```

### Calculate

**Name:** `calculate`

**Class:** [JsonCalculateRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonCalculateRule.java)

**Since version:** 1.1.0

**Parameters**

| Name             | Type                               | Description                                                                   |
| ---------------- | ---------------------------------- | ----------------------------------------------------------------------------- |
| `predicate`      | `Predicate<Object>`                | Determines whether the calculation should be performed for the matching node. |
| `numberFunction` | `Function<BigDecimal, BigDecimal>` | Defines the type of calculation we want to do on the matching value.          |

**Description**

This rule performs some kind of calculation on the JSON Node value matching the JSON Path of the rule. The optional Predicate
we can define allows conditional calculation while the Function that does the transformation defines what we will do.

**Example configuration**

```yaml
name: "calculate"
path: "$.accounts[*].totalComments"
params:
  predicate:
    name: "notNull"
  numberFunction:
    name: "add"
    operand: 1
    scale: 0
```

Applying this would turn this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe",
      "totalComments": 0
    },
    {
      "id": 2,
      "name": "Jane Doe",
      "totalComments": 10
    }
  ]
}
```

into this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe",
      "totalComments": 1
    },
    {
      "id": 2,
      "name": "Jane Doe",
      "totalComments": 11
    }
  ]
}
```

### Copy

**Name:** `copy`

**Class:** [JsonCopyRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonCopyRule.java)

**Since version:** 1.0.0

**Parameters**

| Name    | Type               | Description                                                                                       |
| ------- | ------------------ | ------------------------------------------------------------------------------------------------- |
| `to`    | `JsonPath`         | Defines the destination path, the object we want to extend by adding a child.                     |
| `key`   | `Supplier<String>` | Provides the name of the key we want to add under the node matching the `to` JSON Path parameter. |

**Description**

This rule identifies a single object using the JSON Path we provide in the `path` parameter and copies it as a child
under all of the nodes matching the `to` JSON Path parameter with the new key named as the key Supplier defines.

**Example configuration**

```yaml
name: "copy"
path: "$.accounts[0].name"
params:
  key:
    name: "staticString"
    value: "firstName"
  to:
    value: "$.accounts[0]"
```

Applying this would turn this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe"
    }
  ]
}
```

into this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe",
      "firstName": "John Doe"
    }
  ]
}
```

### Delete from

**Name:** `deleteFrom`

**Class:** [JsonDeleteFromMapRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonDeleteFromMapRule.java)

**Since version:** 1.1.0

**Parameters**

| Name          | Type                | Description                                                                                                            |
| ------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `predicate`   | `Predicate<Object>` | Determines whether any deletion should be performed for the matching node.                                             |
| `keepKey`     | `Predicate<Object>` | The predicate that will be used to test whether a key should be kept, keeping only the matching keys.                  |
| `deleteKey`   | `Predicate<Object>` | The predicate that will be used to test whether a key should be deleted, deleting all the matching keys.               |
| `keepValue`   | `Predicate<Object>` | The predicate that will be used to test whether a key should be kept, keeping only the matching keys.                  |
| `deleteValue` | `Predicate<Object>` | The predicate that will be used to test whether an entry should be deleted, deleting all of them with matching values. |

**Description**

This rule performs a Map operation on the JSON Node matching the JSON Path of the rule, therefore the path must match Objects/Maps
to make it work. All parameters are optional, but it is required to fill at least one of them in order to have meaningful rule
configuration.

**Example configuration**

```yaml
name: "deleteFrom"
path: "$.accounts[*]"
params:
  predicate:
    name: "containsKey"
    key: "address"
  keepKey:
    name: "regex"
    pattern: ^[a-z]+$
  deleteKey:
    name: "regex"
    pattern: ^password$
```

Applying this would turn this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe",
      "totalComments": 0,
      "address": {
        "home": "123 Main street, SomeCity"
      },
      "password": "21fe12e12ef7f8a123db123"     
    },
    {
      "id": 2,
      "name": "Jane Doe",
      "totalComments": 10
    }
  ]
}
```

into this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe",
      "address": {
        "home": "123 Main street, SomeCity"
      }
    },
    {
      "id": 2,
      "name": "Jane Doe",
      "totalComments": 10
    }
  ]
}
```

### Delete

**Name:** `delete`

**Class:** [JsonDeleteRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonDeleteRule.java)

**Since version:** 1.0.0

**Parameters:** none

**Description**

This rule deletes all nodes from the document matching the `path` parameter.

**Example configuration**

```yaml
name: "delete"
path: "$.accounts[*].id"
```

Applying this would turn this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe"
    }
  ]
}
```

into this:

```json
{
  "accounts": [
    {
      "name": "John Doe"
    }
  ]
}
```

### Rename

**Name:** `rename`

**Class:** [JsonRenameRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonRenameRule.java)

**Since version:** 1.0.0

**Parameters**

| Name     | Type               | Description                                                                                                            |
| -------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| `oldKey` | `Supplier<String>` | Provides the name of the key we want to rename under the node matching the `path` parameter at the time of evaluation. |
| `newKey` | `Supplier<String>` | Provides the new name we want to use after the child node was renamed.                                                 |

**Description**

This rule renames the key of a child node identified by the JSON Path we provide in the `path` parameter.

**Example configuration**

```yaml
name: "rename"
path: "$.accounts[*]"
params:
  oldKey:
    name: "staticString"
    value: "name"
  newKey:
    name: "staticString"
    value: "fullName"
```

Applying this would turn this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe"
    },
    {
      "id": 2,
      "name": "Jane Doe"
    }
  ]
}
```

into this:

```json
{
  "accounts": [
    {
      "id": 1,
      "fullName": "John Doe"
    },
    {
      "id": 2,
      "fullName": "Jane Doe"
    }
  ]
}
```

### Replace map

**Name:** `replaceMap`

**Class:** [JsonReplaceMapRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonReplaceMapRule.java)

**Since version:** 1.1.0

**Parameters**

| Name          | Type                                                 | Description                                                                      |
| ------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------- |
| `predicate`   | `Predicate<Object>`                                  | Determines whether any transformation should be performed for the matching node. |
| `mapFunction` | `Function<Map<String, Object>, Map<String, Object>>` | The function that defines what kind of transformation we want to do on the map.  |

**Description**

This rule performs a Map operation on the JSON Node matching the JSON Path of the rule, therefore the path must match Objects/Maps
to make it work. The optional Predicate can be used to condition the transformation on a test, while the Function is responsible
for the heavy-lifting by defining the transformation.

**Example configuration**

```yaml
name: "replaceMap"
path: "$.accounts[*]"
params:
  predicate:
    name: "containsKey"
    key: "billingAddress"
  mapFunction:
    name: "cloneKey"
    from: "billingAddress"
    to: "shippingAddress"
```

Applying this would turn this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe",
      "billingAddress": "123 Main street, SomeCity"     
    },
    {
      "id": 2,
      "name": "Jane Doe"
    }
  ]
}
```

into this:

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe",
      "billingAddress": "123 Main street, SomeCity",
      "shippingAddress": "123 Main street, SomeCity"
    },
    {
      "id": 2,
      "name": "Jane Doe"
    }
  ]
}
```

### Replace

**Name:** `replace`

**Class:** [JsonReplaceRule](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonReplaceRule.java)

**Since version:** 1.0.0

**Parameters**

| Name             | Type                       | Description                                                                          |
| ---------------- | -------------------------- | ------------------------------------------------------------------------------------ |
| `predicate`      | `Predicate<String>`        | Adds an opportunity to filter by value before we apply the replace `stringFunction`. |
| `stringFunction` | `Function<String, String>` | Defines how the existing value needs to change during the operation.                 |

**Description**

This rule is similar to the rename rule, but instead of changing the key of a node, it operates on the value of the
String nodes matching the path parameter.

**Example configuration**

```yaml
name: "replace"
path: "$.accounts..lastName"
params:
  stringFunction:
    name: "regex"
    pattern: (?<firstName>[A-Za-z\-]+) (?<lastName>[A-Za-z\-]+)
    replacement: "${lastName}"
  predicate:
    name: "anyString"
```

Applying this would turn this:

```json
{
  "accounts": [
    {
      "id": 1,
      "firstName": "John",
      "lastName": "John Doe"
    },
    {
      "id": 2,
      "firstName": "Jane",
      "lastName": "Jane Doe"
    }
  ]
}
```

into this:

```json
{
  "accounts": [
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Doe"
    },
    {
      "id": 2,
      "firstName": "Jane",
      "lastName": "Doe"
    }
  ]
}
```
