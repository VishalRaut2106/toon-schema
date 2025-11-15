# Getting Started with TOON Schema

A quick guide to start using TOON Schema for your validation needs.

## 📦 Installation

### 1. Install TOON CLI

```bash
npm install -g @toon-format/cli
```

### 2. Install VS Code Extension (Optional but Recommended)

```bash
code --install-extension vishalraut.vscode-toon
```

Or search for "TOON" in VS Code Extensions marketplace.

## 🚀 Your First Schema

### Step 1: Create a Schema File

Create `person.toon`:

```toon
$schema: https://toon-schema.org/draft/2020-12/schema
$id: https://example.com/person
title: Person
description: A person schema

type: object
required[2]: name,age

properties:
  name:
    type: string
    minLength: 1
    description: Person's full name
  
  age:
    type: integer
    minimum: 0
    maximum: 150
    description: Person's age in years
  
  email:
    type: string
    format: email
    description: Email address
```

### Step 2: Convert to JSON Schema (if needed)

```bash
toon decode person.toon > person.schema.json
```

### Step 3: Use in Your Application

```javascript
// Load the schema
const schema = JSON.parse(fs.readFileSync('person.schema.json'));

// Validate data (using ajv or similar)
const Ajv = require('ajv');
const ajv = new Ajv();
const validate = ajv.compile(schema);

const data = {
  name: "John Doe",
  age: 30,
  email: "john@example.com"
};

const valid = validate(data);
if (!valid) {
  console.log(validate.errors);
}
```

## 📝 Common Patterns

### Pattern 1: Required Fields

```toon
type: object
required[3]: id,name,email
properties:
  id:
    type: integer
  name:
    type: string
  email:
    type: string
    format: email
```

### Pattern 2: Enums

```toon
status:
  type: string
  enum[4]: pending,active,completed,cancelled
```

### Pattern 3: Arrays

```toon
tags:
  type: array
  items:
    type: string
  minItems: 1
  maxItems: 10
  uniqueItems: true
```

### Pattern 4: Nested Objects

```toon
address:
  type: object
  required[2]: street,city
  properties:
    street:
      type: string
    city:
      type: string
    zipCode:
      type: string
      pattern: "^[0-9]{5}$"
```

### Pattern 5: Conditional Validation

```toon
if:
  properties:
    type:
      const: premium
then:
  required[1]: creditCard
else:
  properties:
    creditCard:
      not: {}
```

### Pattern 6: Pattern Properties

```toon
type: object
patternProperties:
  "^[a-z]+$":
    type: string
  "^[0-9]+$":
    type: number
additionalProperties: false
```

## 🎨 VS Code Features

With the TOON extension installed:

### Syntax Highlighting

- Keywords, types, and values are color-coded
- Easy to spot errors visually

### Validation

- Real-time validation as you type
- Error messages show exactly what's wrong

### Conversion

1. Open a `.toon` file
2. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac)
3. Type "TOON: Convert to JSON"
4. New JSON file opens with converted schema

### Snippets

Type these prefixes and press Tab:

- `toon-object` - Object schema template
- `toon-array` - Array schema template
- `toon-string` - String with validation
- `toon-number` - Number with constraints

## 📚 Learn More

### Example Schemas

Check out the [`examples/`](./examples/) directory:

- **[user-registration.toon](./examples/user-registration.toon)** - Form validation
- **[api-response.toon](./examples/api-response.toon)** - API response format
- **[config-file.toon](./examples/config-file.toon)** - Application configuration

### Documentation

- **[README.md](./README.md)** - Overview and features
- **[COMPARISON.md](./COMPARISON.md)** - Side-by-side comparisons with JSON Schema
- **[Meta-Schema](./schemas/meta-schema.toon)** - Complete vocabulary reference

### External Resources

- [TOON Format Specification](https://github.com/toon-format/spec)
- [JSON Schema Documentation](https://json-schema.org/)
- [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=vishalraut.vscode-toon)

## 💡 Tips

### 1. Start Simple

Begin with basic schemas and gradually add complexity:

```toon
# Start here
type: string

# Then add constraints
type: string
minLength: 3
maxLength: 20

# Then add patterns
type: string
minLength: 3
maxLength: 20
pattern: "^[a-zA-Z0-9_-]+$"
```

### 2. Use Inline Arrays

For simple lists, use inline format:

```toon
# Instead of:
required:
  - name
  - email
  - age

# Use:
required[3]: name,email,age
```

### 3. Add Descriptions

Always document your schemas:

```toon
username:
  type: string
  minLength: 3
  maxLength: 20
  pattern: "^[a-zA-Z0-9_-]+$"
  description: Unique username (alphanumeric, dash, underscore only)
  examples[2]: john_doe,alice-123
```

### 4. Reuse with $defs

Define reusable schemas:

```toon
$defs:
  address:
    type: object
    properties:
      street:
        type: string
      city:
        type: string

properties:
  homeAddress:
    $ref: "#/$defs/address"
  workAddress:
    $ref: "#/$defs/address"
```

### 5. Test Your Schemas

Always validate your schemas work correctly:

```bash
# Convert to JSON Schema
toon decode my-schema.toon > my-schema.json

# Test with sample data
ajv validate -s my-schema.json -d sample-data.json
```

## 🐛 Troubleshooting

### Schema Won't Convert

**Problem:** Error when converting TOON to JSON

**Solution:** Check for:
- Proper indentation (use spaces, not tabs)
- Matching quotes
- Valid TOON syntax

### Validation Errors

**Problem:** Schema validates incorrectly

**Solution:**
- Compare with JSON Schema equivalent
- Check keyword spelling
- Verify data types match

### VS Code Extension Issues

**Problem:** Extension not working

**Solution:**
- Restart VS Code
- Check file extension is `.toon`
- Update extension to latest version

## 🤝 Need Help?

- **Issues:** https://github.com/vishalraut2106/toon-schema/issues
- **Discussions:** https://github.com/toon-format/toon/discussions
- **Email:** vishalraut.contact@gmail.com

---

Happy schema writing! 🎉
