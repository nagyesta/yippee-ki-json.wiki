This page contains the bundled Suppliers implementations we offer.

## How to use this document...

Each supplier has only one purpose: supplies an output value. Even though they don't have parameters runtime, we still
need to tell them what they need to supply when they are called. This means that we must use some input parameters most
likely to control this.

Each supplier has a **version** when it was added to the app, a **class** implementing them, a **name** they are 
registered with, an **output type**, a **parameter** list defining how they can be configured, a **description** stating
what they are supposed to do, and we will show an **example configuration** as well.

## Supplier implementations


### Converting supplier

**Name:** `converting`

**Class:** [`ConvertingSupplier`](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/supplier/ConvertingSupplier.java)

**Since version:** 1.2.0

**Output type:** [`Object`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/Object.html)

**Parameters**

| Name           | Type                                                                                                                                                                                                                                                                                                             | Description                                               |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| `stringSource` | [`Supplier`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/function/Supplier.html) < [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html) >                                                                                                   | The supplier of the raw String data we will use as input. |
| `converter`    | [`Function`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/function/Function.html) < [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html) , [`Object`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/Object.html) >  | The function that will convert the string data.           |

**Description**

This supplier allows us to supply more complex objects with the help of a function that can covert
strings into other types. As long as we have the right functions this can be a very powerful supplier.


**Example configuration**

Applying this configuration

```yaml
actions:
  - name: "demo"
    rules:
      - name: "add"
        path: "$.accounts[*]"
        params:
          key: # this is the node defining the first supplier
            name: "staticString"
            value: "address"
          value: # this is the node defining the converting supplier
            name: "converting"
            stringSource: # this supplier would return a lowercase value
              name: "staticString"
              value: "missing"
            converter: # then this function will turn it into Capital
              name: "changeCase"
              to: "CAPITALIZED"
```

On this input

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

Produces this output

```json
{
  "accounts": [
    {
      "id": 1,
      "name": "John Doe",
      "address": "Missing"
    },
    {
      "id": 2,
      "name": "Jane Doe",
      "address": "Missing"
    }
  ]
}
```

In this example the capitalized value of "Missing" was added thanks to the converting supplier.



### File content supplier

**Name:** `file`

**Class:** [`FileContentSupplier`](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/supplier/FileContentSupplier.java)

**Since version:** 1.2.0

**Output type:** [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html)

**Parameters**

| Name      | Type                                                                                                    | Description                                                                                                                        |
| --------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `path`    | [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html)          | The path of the file we want to use as input.                                                                                      |
| `charset` | [`Charset`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/nio/charset/Charset.html) |  ![optoinal](https://img.shields.io/badge/optional-blue) The charset used for reading the contents of the file. Defaults to UTF-8. |

**Description**

This supplier returns the contents of a file as text.


**Example configuration**

Applying this configuration

```yaml
actions:
  - name: "demo"
    rules: # this is where our rule is defined
      - name: "validate"
        path: "$"
        params:
          schema: # this is where our schema validation node is
            name: "jsonSchema"
            source: # using the input JSON file as the schema to validate itself
              name: "file"
              path: "src/main/resources/examples/json/validation-input.json"
          onFailure:
            # we will stop the processing but save partial results
            transformation: "SKIP_REST"
            # add violation errors to the document itself
            violation: "COMMENT_JSON"
```

On this input

```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "properties": {
    "$schema": {
      "type": "string",
      "const": "http://json-schema.org/draft-07/schema"
    },
    "properties": {
      "type": "object",
      "properties": {
        "$schema": {
          "type": "object"
        },
        "properties": {
          "type": "object"
        }
      },
      "required": [
        "$schema",
        "properties"
      ],
      "additionalProperties": false
    }
  },
  "additionalProperties": false
}
```

Produces this output

```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "properties": {
    "$schema": {
      "type": "string",
      "const": "http://json-schema.org/draft-07/schema"
    },
    "properties": {
      "type": "object",
      "properties": {
        "$schema": {
          "type": "object"
        },
        "properties": {
          "type": "object"
        }
      },
      "required": [
        "$schema",
        "properties"
      ],
      "additionalProperties": false
    }
  },
  "additionalProperties": false,
  "$_yippee-schema-violation": [
    {
      "message": "$.additionalProperties: is not defined in the schema and the schema does not allow additional properties",
      "path": "$"
    }
  ]
}
```

In this example our file supplier provided the contents of the schema.



### HTTP resource content supplier

**Name:** `httpResource`

**Class:** [`HttpResourceContentSupplier`](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/supplier/HttpResourceContentSupplier.java)

**Since version:** 1.2.0

**Output type:** [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html)

**Parameters**

| Name          | Type                                                                                                                                                                                                                                                                                          | Description                                                                                                                            |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `uri`         | [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html)                                                                                                                                                                                                | The URI we want to send the request to.                                                                                                |
| `httpMethod`  | [`HttpMethod`](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/http/HttpMethod.java)                                                                                                                                                 |  ![optoinal](https://img.shields.io/badge/optional-blue) The HTTP request method we want to use. Defaults to GET.                      |
| `httpHeaders` | [`Map`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Map.html) < [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html) , [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html) >  |  ![optoinal](https://img.shields.io/badge/optional-blue) HTTP headers we want to send with our request.                                |
| `charset`     | [`Charset`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/nio/charset/Charset.html)                                                                                                                                                                                       |  ![optoinal](https://img.shields.io/badge/optional-blue) The charset used for reading the contents of the response. Defaults to UTF-8. |

**Description**

This supplier returns the contents of an HTTP resource as text.


**Example configuration**

Applying this configuration

```yaml
actions:
  - name: "demo"
    rules: # this is where our rule is defined
      - name: "add"
        path: "$"
        params:
          key: # we will add the content under the example node
            name: "staticString"
            value: "example"
          value:
            name: "converting"
            stringSource:
              name: "httpResource" # this is the supplier downloading the content
              uri: "https://raw.githubusercontent.com/nagyesta/yippee-ki-json/main/src/test/resources/json/example.json"
              httpMethod: "GET"
            converter: # this converter parses our downloaded response
              name: "jsonParse"
```

On this input

```json
{
  "uri": "example.json",
  "method": "GET"
}
```

Produces this output

```json
{
  "uri": "example.json",
  "method": "GET",
  "example": {
    "accounts": [
      {
        "id": 1,
        "name": "John Doe",
        "email": "johndoe@example.com"
      },
      {
        "id": 2,
        "name": "Peter Parker",
        "email": "spiderman@example.com"
      },
      {
        "id": 3,
        "name": "Jane Doe",
        "email": "jnedoe@example.com"
      },
      {
        "id": 4,
        "name": "John Smith",
        "email": "jsmith@example.com"
      }
    ]
  }
}
```

In this example we have downloaded a file and saved it's contents.



### JSON schema supplier

**Name:** `jsonSchema`

**Class:** [`JsonSchemaSupplier`](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/supplier/JsonSchemaSupplier.java)

**Since version:** 1.2.0

**Output type:** `JsonSchema`

**Parameters**

| Name     | Type                                                                                                                                                                                                            | Description                                                               |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `source` | [`Supplier`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/function/Supplier.html) < [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html) >  | The supplier of the String of the JSON Schema which we will use as input. |

**Description**

This supplier returns a JSON schema from the string input provided in the configuration.


**Example configuration**

Applying this configuration

```yaml
actions:
  - name: "demo"
    rules: # this is where our rule is defined
      - name: "validate"
        path: "$"
        params:
          schema: # this is where our schema validation node is
            name: "jsonSchema"
            source: # using the input JSON file as the schema to validate itself
              name: "file"
              path: "src/main/resources/examples/json/validation-input.json"
          onFailure:
            # we will stop the processing but save partial results
            transformation: "SKIP_REST"
            # add violation errors to the document itself
            violation: "COMMENT_JSON"
```

On this input

```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "properties": {
    "$schema": {
      "type": "string",
      "const": "http://json-schema.org/draft-07/schema"
    },
    "properties": {
      "type": "object",
      "properties": {
        "$schema": {
          "type": "object"
        },
        "properties": {
          "type": "object"
        }
      },
      "required": [
        "$schema",
        "properties"
      ],
      "additionalProperties": false
    }
  },
  "additionalProperties": false
}
```

Produces this output

```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "properties": {
    "$schema": {
      "type": "string",
      "const": "http://json-schema.org/draft-07/schema"
    },
    "properties": {
      "type": "object",
      "properties": {
        "$schema": {
          "type": "object"
        },
        "properties": {
          "type": "object"
        }
      },
      "required": [
        "$schema",
        "properties"
      ],
      "additionalProperties": false
    }
  },
  "additionalProperties": false,
  "$_yippee-schema-violation": [
    {
      "message": "$.additionalProperties: is not defined in the schema and the schema does not allow additional properties",
      "path": "$"
    }
  ]
}
```

In this example we have provided a local file (which happens to be the input file) as schema.



### SchemaStore schema supplier

**Name:** `schemaStore`

**Class:** [`SchemaStoreSchemaContentSupplier`](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/supplier/SchemaStoreSchemaContentSupplier.java)

**Since version:** 1.2.0

**Output type:** [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html)

**Parameters**

| Name         | Type                                                                                           | Description                                                          |
| ------------ | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `schemaName` | [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html) | The name of the JSON schema as found in the SchemaStore.org catalog. |

**Description**

This supplier returns a JSON schema downloaded from [SchemaStore.org](https://www.schemastore.org/json/) .


**Example configuration**

Applying this configuration

```yaml
actions:
  - name: "demo"
    rules: # this is where our rule is defined
      - name: "validate"
        path: "$"
        params:
          schema: # this is where our schema validation node is
            name: "jsonSchema"
            source: # this is where our schema download node is
              name: "schemaStore"
              schemaName: "Yippee-Ki-JSON configuration YML"
          onFailure:
            # we will continue despite the failure
            transformation: "CONTINUE"
            # add violation errors to the document itself
            violation: "COMMENT_JSON"
```

On this input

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

Produces this output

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
  ],
  "$_yippee-schema-violation": [
    {
      "message": "$.actions: is missing but it is required",
      "path": "$"
    },
    {
      "message": "$.accounts: is not defined in the schema and the schema does not allow additional properties",
      "path": "$"
    }
  ]
}
```

In this example we have validated a clearly incompatible input against our own YML schema.



### Static JSON supplier

**Name:** `staticJson`

**Class:** [`StaticJsonSupplier`](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/supplier/StaticJsonSupplier.java)

**Since version:** 1.1.0

**Output type:** [`Object`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/Object.html)

**Parameters**

| Name    | Type                                                                                           | Description                                                                |
| ------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `value` | [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html) | The static JSON value we want to supply every time our supplier is called. |

**Description**

This supplier allows us to supply more complex objects using a JSON representation in our configuration.


**Example configuration**

Applying this configuration

```yaml
actions:
  - name: "demo"
    rules:
      - name: "add"
        path: "$.accounts[*]"
        params:
          key: # this is the node defining the first supplier
            name: "staticString"
            value: "address"
          value: # this is the node defining the second supplier
            name: "staticJson"
            value: '{"home":"123 Main street, SomeCity"}'
```

On this input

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

Produces this output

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
      "address": {
        "home": "123 Main street, SomeCity"
      }
    }
  ]
}
```

In this example the second supplier will return an Object containing the "home" key when called.



### Static String supplier

**Name:** `staticString`

**Class:** [`StaticStringSupplier`](https://github.com/nagyesta/yippee-ki-json/blob/main/src/main/java/com/github/nagyesta/yippeekijson/core/supplier/StaticStringSupplier.java)

**Since version:** 1.0.0

**Output type:** [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html)

**Parameters**

| Name    | Type                                                                                           | Description                                                              |
| ------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `value` | [`String`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html) | The static value that must be returned each time the supplier is called. |

**Description**

This supplier is essentially a fancy way of using a String literal.
Whatever value you add to the config, it will be returned as is.


**Example configuration**

Applying this configuration

```yaml
actions:
  - name: "demo"
    rules:
      - name: "add"
        path: "$.accounts[*]"
        params:
          key: # this is the node defining the first supplier
            name: "staticString"
            value: "address"
          value: # this is the node defining the second supplier
            name: "staticJson"
            value: '{"home":"123 Main street, SomeCity"}'
```

On this input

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

Produces this output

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
      "address": {
        "home": "123 Main street, SomeCity"
      }
    }
  ]
}
```

This example will return "address" whenever the first supplier is called.

