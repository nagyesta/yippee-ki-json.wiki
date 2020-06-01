This page lists all the existing rule implementations we have to offer.

## How to use this document...

Each rule has two mandatory parameters and can have additional parameters on top of those at the discretion of the
implementation. We will detail only the additional parameters at the specific rules to avoid copy-pasting the basics.

The mandatory configuration parameters are:

| Parameter | Example       | Description                                                                  |
| --------- | ------------- | ---------------------------------------------------------------------------- |
| `name`    | `rule-name`   | The name used when the rule is registered.                                   |
| `path`    | `$.json.path` | The path used to find out which parts of the JSON are in scope for the rule. |

The optional parameters are defined under the `pararm` object.

Each rule has a **version** when it was added to the app, a **class** implementing them, a **name** they are registered with,
a **parameter** list defining how they can be configured, a **description** stating what they are supposed to do and we will
show an **example configuration** as well.

## Rule implementations

### Add

**Name:** `add`

**Class:** [JsonAddRule](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonAddRule.java)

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

### Copy

**Name:** `copy`

**Class:** [JsonCopyRule](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonCopyRule.java)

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

### Delete

**Name:** `delete`

**Class:** [JsonDeleteRule](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonDeleteRule.java)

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

**Class:** [JsonRenameRule](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonRenameRule.java)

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

### Replace

**Name:** `replace`

**Class:** [JsonReplaceRule](https://github.com/nagyesta/yippee-ki-json/blob/master/src/main/java/com/github/nagyesta/yippeekijson/core/rule/impl/JsonReplaceRule.java)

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
