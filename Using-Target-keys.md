The general JSON structure will apply the specified markup to every instance of a field.  However, it is sometimes necessary to have a specific instance of a field use different markup.  For example, the `title` field may need an `<h1>` wrapper when used on as a page title, but `<h2>` when used as a teaser title.

This is where Target keys come into play.  Within a field definition it is possible to use a special key to indicate a definition that should be used in that instance: `bundle:x` and `view-mode:x` where `x` is the machine name of the targeted bundle (aka content type) or view mode.

So a field definition can look like this:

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
  },
  "view-mode:full-content" : {
    "outer-wrapper" : {
      "markup" : "div"
    },
    "title-wrapper" : {
      "markup" : "#hide#"
    },
    "inner-wrapper" : {
      "markup" : "#none#"
    },
    "item-wrapper" : {
      "markup" : "p"
    }
  },
  "bundle:page" : {
    "outer-wrapper" : {
      "markup" : "#none#"
    },
    "title-wrapper" : {
      "markup" : "#hide#"
    },
    "inner-wrapper" : {
      "markup" : "p"
    },
    "item-wrapper" : {
      "markup" : "span"
    }
  }
}
```

It should be noted that all control values and templates are supported, they are not used here for brevity.  However, given this field definition, the field `field-name` would be given the default markup:

```html
<div>
  <h1>Field title</h1>
  <ul>
    <li>First field value</li>
    <li>Second field value</li>
  </ul>
</div>
```

Except when it is used in the `full-content` view mode.  Then it would get this markup:

```html
<div>
  <p>First field value</p>
  <p>Second field value</p>
</div>
```

However, if the current view mode is not `full-content` but the current bundle is `page`, the field would get the following markup:

```html
<p>
  <span>First field value</span>
  <span>Second field value</span>
</p>
```

Note that unless nesting is used (explained below), the `bundle:x` target definition will overwrite the default, and the `view-mode:x` target definition will overwrite both the default and the `bundle:x` target definition.

# Nesting Targets

It is possible to nest `bundle:x` definitions inside `view-mode:x` definitions, although not the other way around.  This allows definitions to target specific bundles when they are using a view-mode.  A field definition using target nesting would look like this:

```json
"field-name" : {
...
  "view-mode:full-content" : {
    "outer-wrapper" : {
      "markup" : "div"
    },
    "title-wrapper" : {
      "markup" : "#hide#"
    },
    "inner-wrapper" : {
      "markup" : "#none#"
    },
    "item-wrapper" : {
      "markup" : "p"
    },
    "bundle:page" : {
      "outer-wrapper" : {
        "markup" : "#none#"
      },
      "title-wrapper" : {
        "markup" : "#hide#"
      },
      "inner-wrapper" : {
        "markup" : "p"
      },
      "item-wrapper" : {
        "markup" : "span"
      }
    }
  }
}
```

This sets up default field markup for the `full-content` view mode of:

```html
<div>
  <p>First field value</p>
  <p>Second field value</p>
</div>
```

Except when the bundle is `page`, when the `full-content` view mode will use the following markup:

```html
<p>
  <span>First field value</span>
  <span>Second field value</span>
</p>
```

Nesting a `bundle:x` inside a `view-mode:x` allows very fine-grained control over the markup generated for a field. 

# Notes
* `bundle:x` can be nested inside `view-mode:x`, but not the other way around
* `bundle` will be renamed `content-type` in future releases of the field markup module
* Both target keys will likely be changed to a more JSON structure: `"content-type: { "type-name" : { ... }}` and `"view-mode" : { "view-name" : { ... }}`
