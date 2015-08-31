The `template` key will take the field definition given in the value and use it as the base JSON for the current field.  A template can be anything from a full definition including all wrappers to just a single wrapper, but there can only be one template per "level". That is, a field definition can have a template, but a different template can be used if a target key such as `bundle` (soon to be `content-type`) or `view-mode` is used (see [Using Target keys](https://github.com/martin-wessel-topfloor/Field-Markup/wiki/Using-Target-keys) for more information).

Using templates involved creating the template and then calling it for a field.  While it is possible to use an existing field definition as a template, the convention is to create a separate definition using hashes to surround the template name.  This follows the convention of using hashes to mark control values and placeholders.  There is no limit on the number of templates available in the JSON.

So a simple template  could look something like this:

```json
"#unordered-list#" : {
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
},

"field-name" {
  "template" : "#unordered-list#"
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

Note that while not included for brevity, control values or placeholders are valid in templates as well.

# Overriding Template Settings
While templates can be used to set all the field settings, it is also possible to override those settings.  So with a JSON structure like this: 

```json
"#unordered-list#" : {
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
},

"field-name" {
  "template" : "#unordered-list#",
  "title-wrapper" : {
    "markup" : "#hide#"
  }
}
```

Would generate markup like this:

```html
<div>
  <ul>
    <li>First field value</li>
    <li>Second field value</li>
  </ul>
</div>
```

