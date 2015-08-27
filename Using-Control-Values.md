While the primary focus of the module is to create markup, sometimes it's necessary to remove or suppress markup, especially if it's been defined in a template.  Two control values are provided for this: `#none#` and `#hide#`.  While each value removes markup, they have a different focus.

# Using `#none#`

`#none#` can be used for any wrapper, and removes any markup while retaining the inner content.  Given a JSON structure like this:

```json
"field-name" : {
  "outer-wrapper" : {
    "markup" : "#none#"
  },
  "title-wrapper" : {
    "markup" : "h1"
  },
  "inner-wrapper" : {
    "markup" : "#none#"
  },
  "item-wrapper" : {
    "markup" : "p"
  }
}
```

The module will generate markup like this:

```html
<h1>Field title</h1>
<p>First field value</p>
<p>Second field value</p>
```

Note that `#none#` is only valid with a `markup` key.  It will be ignored in all other keys.  Also, notice the use of `#none#` in the `outer-wrapper`; it suppressed the markup for that level but allowed the actual content to be displayed.

# Using `#hide#`
`#hide#` only works for the `markup` key in `title-wrapper` and removes both the title's markup and the title text.  For example, giving this JSON:

```json
"field-name" : {
  "outer-wrapper" : {
    "markup" : "#none#"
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
}
```

The module will generate markup like this:

```html
<p>First field value</p>
<p>Second field value</p>
```
Had we used `#none#` as the value for `title-wrapper` `markup`, the field title would have been displayed without any markup.

# Notes
* By default, the module will not generate markup unless it sees a `markup` key.  Using `#none#` makes the intent of the JSON clearer, but more importantly will override any markup set up in a template.
* `#none#` is only valid for the `markup` key and must be the only value; it is ignored for all other keys
* `#hide#` is only valid for the `markup` key for the `title-wrapper` area; it will be ignored for all other keys