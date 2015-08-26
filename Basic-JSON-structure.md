# Creating Markup
Because Field Markup follows the Expert field markup provided by Display Suite, it provides the same structure:

```json
"field-name" : {
  "outer-wrapper" : {
  },
  "title-wrapper" : {
  },
  "inner-wrapper" : {
  },
  "item-wrapper" : {
  }
}
```
Where:

```field-name``` is the machine name of the field you are targeting

```outer-wrapper``` is the markup that surrounds the entire field, including the field title (if shown)

```title-wrapper``` is the markup that surrounds just the fields title (if shown)

```inner-wrapper``` is the markup that will wrap the field contents, but outside any multi-value fields

```item-wrapper``` is the markup that will wrap each value in a multi-value field or the contents of a single value field.

So a simple structure could look something like this:

```json
"field-name" : {
  "outer-wrapper" : {
    "markup" : "div"
  },
  "title-wrapper" : {
    "markup" : "h1"
  },
  "inner-wrapper" : {
    "markup" : "ul"
  },
  "item-wrapper" : {
    "markup" : "li"
  }
}
```

Which would generate markup like this:

```html
<div>
  <h1>Field title</h1>
  <ul>
    <li>First field value</li>
    <li>Second field value</li>
  </ul>
</div>
```

# IDs, Classes, and Attributes
Simply adding HTML markup wouldn't be too useful if it wasn't possible to add IDs, classes, or attributes.  Fortunately it's possible to do so by adding specific keys to the JSON structure:

```json
"field-name" : {
  "outer-wrapper" : {
    "markup"  : "div",
    "id"      : "field-id",
    "class" : "first-class second-class"
  },
  "title-wrapper" : {
    "markup"  : "h1",
    "class" : "field-title"
  },
  "inner-wrapper" : {
    "markup" : "ul"
  },
  "item-wrapper" : {
    "markup"     : "li",
    "attributes" : "data-attribute=\"value\""
  }
}
```
Which would generate markup like this:

```html
<div id="field-id" class="first-class second-class">
  <h1 class="field-title">Field title</h1>
  <ul>
    <li data-attribute="value">First field value</li>
    <li data-attribute="value">Second field value</li>
  </ul>
</div>
```

Note the \" structure in the `item-wrapper`.  This allows quotations to be embedded inside JSON strings.

## Using placeholders or merge codes

# Targeting specific field instances

# Overriding output (control values)

# Using Templates

# Complex markup structures

# Adding content

# Altering field content

Be sure to introduce targets, placeholders, control values but use the other wiki pages to go into greater detail.