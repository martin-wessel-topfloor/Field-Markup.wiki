It is possible to nest wrappers at any level.  While the typical structure for a wrapper would be something like:

```json
"inner-wrapper" : {
  "markup" : "ul"
},
"item-wrapper" : {
  "markup" : "li"
}
```
which would product markup like: 

```html
<ul>
  <li>Field contents</li>
</ul>
```

It is possible to create more complex structures if needed.  To do so, use the ```wrappers``` key instead of ```markup```:

```json
"inner-wrapper" : {
  "markup" : "ul"
},
"item-wrapper" : {
  "wrappers" : {
    "first-wrapper" : {
      "markup" : "li"
    },
    "second-wrapper" : {
      "markup" : "div"
    }
  }
}
```

Note that inside of ```wrappers``` the keys are user-defined but are ignored when creating the module.  The order, however, is important.  The JSON above would create markup like:

```html
<ul>
  <li>
    <div>Field contents</div>
  </li>
</ul>
```

This allows for creating very complex markup structures.  And while these examples use only the ```markup``` key for brevity, all keys are supported so it is possible to add IDs, classes, and even use merge codes.

It should also be noted that using the ```prefix``` and ```suffix``` keys provides a way to add simple additional markup.  The JSON example above could also have been written as:

```json
"inner-wrapper" : {
  "markup" : "ul"
},
"item-wrapper" : {
  "markup" : "li",
  "prefix" : "<div>",
  "suffix" : "</div>"
}
```

Using this format, however, does not allow using merge codes or any other control structures.
