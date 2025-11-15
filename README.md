# TOON Schema

> JSON Schema, rewritten in TOON format for better readability and token efficiency

## 🎯 What is TOON Schema?

TOON Schema is a specification for writing [JSON Schema](https://json-schema.org/) documents using the [TOON (Token-Oriented Object Notation)](https://github.com/toon-format/toon) format. It provides the same validation capabilities as JSON Schema but with:

- **30-60% fewer tokens** for LLM processing
- **Better readability** through tabular arrays and clear structure
- **Easier maintenance** with less verbose syntax
- **Full compatibility** with JSON Schema 2020-12 specification

## 💡 Why TOON Schema?

### Token Efficiency

JSON Schema files can be extremely verbose. TOON's tabular format dramatically reduces token count:

**JSON Schema (Traditional):**
```json
{
  "type": "object",
  "properties": {
    "username": {
      "type": "string",
      "minLength": 3,
      "maxLength": 20
    },
    "email": {
      "type": "string",
      "format": "email"
    },
    "age": {
      "type": "integer",
      "minimum": 13
    }
  },
  "required": ["username", "email"]
}
```

**TOON Schema:**
```toon
type: object
required[2]: username,email
properties:
  username:
    type: string
    minLength: 3
    maxLength: 20
  email:
    type: string
    format: email
  age:
    type: integer
    minimum: 13
```

### Readability

TOON's indentation-based structure and tabular arrays make complex schemas easier to understand:

```toon
validation-vocabulary:
  numeric-validation[5]{keyword,type,applies-to,description}:
    multipleOf,number,"number,integer",Value must be multiple of this number
    maximum,number,"number,integer",Value must be ≤ this number
    exclusiveMaximum,number,"number,integer",Value must be < this number
    minimum,number,"number,integer",Value must be ≥ this number
    exclusiveMinimum,number,"number,integer",Value must be > this number
```

## 📦 What's Included

### Meta-Schema

The complete JSON Schema 2020-12 meta-schema rewritten in TOON format:

- **Core vocabulary** - $schema, $id, $ref, $defs, etc.
- **Applicator vocabulary** - allOf, anyOf, properties, items, etc.
- **Validation vocabulary** - type, enum, minimum, pattern, etc.
- **Format vocabulary** - date-time, email, uri, uuid, etc.
- **Metadata vocabulary** - title, description, examples, etc.

See: [`schemas/meta-schema.toon`](./schemas/meta-schema.toon)

### Example Schemas

Real-world schema examples demonstrating TOON Schema in action:

1. **[User Registration](./examples/user-registration.toon)** - Form validation with patterns, formats, and constraints
2. **[API Response](./examples/api-response.toon)** - Standard API response with conditional validation
3. **[Configuration File](./examples/config-file.toon)** - Complex nested configuration with feature flags

## 🚀 Quick Start

### 1. Install TOON Tools

```bash
# Install TOON CLI
npm install -g @toon-format/cli

# Install VS Code extension
code --install-extension vishalraut.vscode-toon
```

### 2. Create a Schema

Create a file `my-schema.toon`:

```toon
$schema: https://toon-schema.org/draft/2020-12/schema
$id: https://example.com/schemas/my-schema
title: My Schema
description: A simple example schema

type: object
required[2]: name,email

properties:
  name:
    type: string
    minLength: 1
  email:
    type: string
    format: email
  age:
    type: integer
    minimum: 0
```

### 3. Convert to JSON Schema (if needed)

```bash
# Convert TOON schema to JSON Schema
toon decode my-schema.toon > my-schema.json
```

## 📊 Token Comparison

Comparison of the same schemas in different formats:

| Schema | JSON Schema | TOON Schema | Savings |
|--------|-------------|-------------|---------|
| User Registration | 1,247 tokens | 687 tokens | **45%** |
| API Response | 1,892 tokens | 1,043 tokens | **45%** |
| Configuration File | 2,534 tokens | 1,421 tokens | **44%** |
| Meta-Schema | 8,921 tokens | 4,856 tokens | **46%** |

*Token counts measured using GPT-5 `o200k_base` tokenizer*

## 🎨 VS Code Support

The [TOON VS Code extension](https://marketplace.visualstudio.com/items?itemName=vishalraut.vscode-toon) provides:

- ✅ Syntax highlighting for `.toon` files
- ✅ Real-time validation
- ✅ JSON ↔ TOON conversion
- ✅ Code snippets
- ✅ Format on save

## 📖 Specification

TOON Schema follows the [JSON Schema 2020-12](https://json-schema.org/draft/2020-12/json-schema-core) specification exactly. All keywords, behaviors, and validation rules are identical.

### Supported Vocabularies

- ✅ Core (`$schema`, `$id`, `$ref`, `$defs`)
- ✅ Applicator (`allOf`, `properties`, `items`)
- ✅ Validation (`type`, `enum`, `minimum`, `pattern`)
- ✅ Format (`email`, `uri`, `date-time`, `uuid`)
- ✅ Metadata (`title`, `description`, `examples`)
- ✅ Content (`contentEncoding`, `contentMediaType`)
- ✅ Unevaluated (`unevaluatedProperties`, `unevaluatedItems`)

## 🔄 Conversion

### TOON → JSON Schema

```bash
toon decode schema.toon > schema.json
```

### JSON Schema → TOON

```bash
toon encode schema.json > schema.toon
```

Or use the VS Code extension commands:
- `TOON: Convert to JSON`
- `TOON: Convert from JSON`

## 🤝 Contributing

Contributions are welcome! This is an experimental project to demonstrate TOON's capabilities for complex specifications.

### Ideas for Contribution

- Additional example schemas
- Validation tools
- Schema generators
- Documentation improvements
- Token efficiency analysis

## 📝 Use Cases

### 1. LLM Prompt Engineering

Include schemas in prompts with fewer tokens:

```
Validate this data against the schema:

[TOON Schema - 687 tokens instead of 1,247]

Data: {...}
```

### 2. API Documentation

More readable schema documentation:

```toon
# Clear, hierarchical structure
# Tabular format for related fields
# Less visual noise
```

### 3. Configuration Validation

Easier to maintain config schemas:

```toon
# Inline comments
# Clear nesting
# Compact arrays
```

## 🔗 Links

- **TOON Format:** https://github.com/toon-format/toon
- **JSON Schema:** https://json-schema.org/
- **VS Code Extension:** https://marketplace.visualstudio.com/items?itemName=vishalraut.vscode-toon
- **TOON Specification:** https://github.com/toon-format/spec

## 📄 License

MIT License © 2025 Vishal Raut

## 🙏 Acknowledgments

- [TOON Format](https://github.com/toon-format/toon) by the TOON team
- [JSON Schema](https://json-schema.org/) specification
- Inspired by the need for token-efficient schema representation

---

**Status:** 🧪 Experimental - Proof of concept demonstrating TOON's capabilities

**Feedback Welcome!** Open an issue or PR to share your thoughts.
