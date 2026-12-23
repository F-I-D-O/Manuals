# JSON

- [Wikipedia](https://en.wikipedia.org/wiki/JSON)
- [Official website](https://www.json.org/json-en.html)

# Pretty Printing
An easy way to pretty print JSON is to use the JSON Viewer plugin in Notepad++. After the installation. click `plugins` -> `JSON Viewer` -> `Format JSON`.

# JSON Schema

- [Wikipedia](https://en.wikipedia.org/wiki/JSON_Schema)
- [Official website](https://json-schema.org/)
- [Keywords Index](https://json-schema.org/understanding-json-schema/keywords)

JSON Schema is a JSON-based format for defining the structure of JSON data, similar to XML Schema. It can be used to validate JSON data.

Typically, each property in the JSON file has a corresponding object in the JSON Schema. That object has the following properties:

- [`type`](https://json-schema.org/understanding-json-schema/reference/type): the type of the property
- `title`: the short description of the property
- `description`: the long description of the property
- `properties`: an object defining the child properties of the property, if the property is an object
- `items`: an object defining the items of the property, if the property is an array


## Root object of the JSON Schema

The root object of the JSON Schema describes the root object of the JSON file. Additionally, it usually has the following properties:

- [`$schema`](https://json-schema.org/understanding-json-schema/reference/schema): the URI of the JSON Schema draft that is used. Not required, but recommended.
- [`$id`](https://json-schema.org/understanding-json-schema/reference/id): the unique identifier of the JSON Schema. Again, not required, but recommended.


## Data Types
[official documentation](https://json-schema.org/understanding-json-schema/reference/type)

Type of the property is typically specified using the `type` keyword. The possible values are:

- **scalar**:
    - `boolean`
    - `integer`
    - `number`
    - `regular expression`
    - `string`
- **compound**
    - `array`
    - `object`
- `null`

Additionally, enums are supported as a constraint rather than an actual type. The [`enum` keyword](https://json-schema.org/understanding-json-schema/reference/enum) can be used for it:

```json
{
    "type": "string",
    "enum": ["red", "green", "blue"]
}
```


## Conditions
[official documentation](https://json-schema.org/understanding-json-schema/reference/conditionals#ifthenelse)

We can use programming-like branching objects to define conditional properties. The syntax is:

```json
{
    "if": {
        <object defining the condition>
    },
    "then": {
        <schema if the condition is true>
    },
    "else": {
        <schema if the condition is false>
    }
}
```

Example:
```json
{
    "if": {
        "properties": {
            "country": { "const": "United States of America" }
        }
    },
    "then": {
        "properties": {
            "postal_code": { "pattern": "[0-9]{5}(-[0-9]{4})?" }
        }
    },
    "else": {
        "properties": {
            "postal_code": { "pattern": "[A-Z][0-9][A-Z] [0-9][A-Z][0-9]" }
        }
    }
}
```
Note that we can go much deeper in the hierarchy in all of the three branches. We can even follow references to other schemas.


## Schema Composition
[official documentation](https://json-schema.org/understanding-json-schema/reference/combining)

There are some logical operators objects we can use to compose schemas. Example:
```json
{
    "allOf": [
        {
            "if": {
                "properties": {
                    "country": { "const": "United States of America" }
                }
            },
            "then": {
                "properties": {
                    "postal_code": { "pattern": "[0-9]{5}(-[0-9]{4})?" }
                }
            },
        }
        {
            "if": {
                "properties": {
                    "country": { "const": "United Kingdom" }
                }
            },
            "then": {
                "properties": {
                    "postal_code": { "pattern": "[A-Z][0-9][A-Z] [0-9][A-Z][0-9]" }
                }
            },
        }
    ]
}
```
This is the only way how to use two if-then-else on the same level of the hierarchy, but there are other composition operators:

- [`allOf`](https://json-schema.org/understanding-json-schema/reference/combining#allof): all of the schemas must be valid
- [`anyOf`](https://json-schema.org/understanding-json-schema/reference/combining#anyof): any of the schemas must be valid
- [`oneOf`](https://json-schema.org/understanding-json-schema/reference/combining#oneof): exactly one of the schemas must be valid


## Referencing other JSON Schemas

- [`$ref` reference](https://json-schema.org/draft/2020-12/json-schema-core#ref)
- [Official documentation](https://json-schema.org/learn/getting-started-step-by-step#add-an-external-reference)

When the complexity of the JSON Schema grows, and we may need to use the same child objects in multiple places, it may be helpful to split the JSON Schema into multiple files. We can use the [`$ref`](https://json-schema.org/understanding-json-schema/keywords#dollarref) keyword to reference other JSON Schemas. This way, the context must validate against the referenced schema. Example:

```json
{
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "$id": "https://example.com/root_schema.json",
    "title": "Root Schema",
    "description": "A schema for a root object",
    "properties": {
        "child": {
            "description": "A child object",
            "$ref": "https://example.com/child_schema.json"
        }
    }
}
```
Above, the `child` property must validate against the schema defined in `child_schema.json`

Note that `$ref` validates the value against the referenced schema **in addition to any other constraints defined in the current schema.**. Therefore, the following examples are equivalent:

Example:
```json
{
  "$ref": "#/$defs/base",
  <any other properties or constraints>
}

{
  "allOf": [
    { "$ref": "#/$defs/base" },
    { "<any other properties or constraints>" }
  ]
}
```

We can use the `$ref` to model various patterns:

- **child objects**: we can define a child object in a separate schema file and reference it using `$ref`:
    - `child_schema.json`:
        ```json
        {
            "$schema": "https://json-schema.org/draft/2020-12/schema",
            "$id": "https://example.com/child_schema.json",
            "title": "Child Schema",
            "description": "A schema for a child object",
            "properties": {
                "name": {
                    "type": "string"
                }
            }
        }
        ```
    - `root_schema.json`:
        ```json
        {
            "$schema": "https://json-schema.org/draft/2020-12/schema",
            "$id": "https://example.com/root_schema.json",
            "title": "Root Schema",
            "description": "A schema for a root object",
            "properties": {
                "child": {
                    "description": "A child object",
                    "$ref": "https://example.com/child_schema.json"
                }
            }
        }
        ```
- **Inheritance**: we can define a base schema and extend it by referencing it using `$ref`:
    - `base_schema.json`:
        ```json
        {
            "$schema": "https://json-schema.org/draft/2020-12/schema",
            "$id": "https://example.com/base_schema.json",
            "title": "Base Schema",
            "description": "A schema for a base object",
            "properties": {
                "id": {
                    "type": "string"
                }
            }
        }
        ```
    - `extended_schema.json`:
        ```json
        {
            "$schema": "https://json-schema.org/draft/2020-12/schema",
            "$id": "https://example.com/extended_schema.json",
            "title": "Extended Schema",
            "description": "A schema that extends the base schema",
            "$ref": "https://example.com/base_schema.json",
            "properties": {
                "name": {
                    "type": "string"
                }
            }
        }
        ```
    - [Official documentation](https://json-schema.org/blog/posts/modelling-inheritance)

### Referencing schemas in the same file

- [Official documentation](https://json-schema.org/understanding-json-schema/structuring#defs)
- [Reference](https://json-schema.org/draft/2020-12/draft-bhutton-json-schema-00#rfc.section.8.2.4)

We can also embed the schema directly in the root object of the JSON Schema. For defining an embedded schema, we can use the `$defs` property. The value of this property is an object, where the keys are the names of the embedded schemas, and the values are the schemas themselves. Example:
```json
{
    "$defs": {
        "child": {
            "type": "object"
        }
    }
    "childs": {
        "type": "array",
        "items": {
            "$ref": "#/$defs/child"
        }
    }
}
```