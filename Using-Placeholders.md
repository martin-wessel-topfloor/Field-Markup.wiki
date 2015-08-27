Placeholders allow you to create classes and id's specific to the particular field instance.  For example, a text field in a content type allows up to ten values and one node has three while another has five.  Using a JSON structure like this:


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
    "markup" : "li",
    "class"  : "item-row-#zebra# item-#delta# #firstlast# 
  }
}
```

Would generate markup like this for the first node with three items:

```html
<div>
  <h1>Field title</h1>
  <ul>
    <li class="item-row-odd item-1 first">First field value</li>
    <li class="item-row-even item-2 ">Second field value</li>
    <li class="item-row-odd item-3 last">Third field value</li>
  </ul>
</div>
```

And the following markup for the node with five items:

```html
<div>
  <h1>Field title</h1>
  <ul>
    <li class="item-row-odd item-1 first">First field value</li>
    <li class="item-row-even item-2 ">Second field value</li>
    <li class="item-row-odd item-3 ">Third field value</li>
    <li class="item-row-even item-4 ">Fourth field value</li>
    <li class="item-row-odd item-5 last">Fifth field value</li>
  </ul>
</div>
```


# Available Placeholders

| Placeholder   | Available in  | Usable in       | Notes
| ------------- | ------------- | --------------  | ------------- 
| `#fieldid#`   | `id`<br>`class` | `outer-wrapper`<br>`title-wrapper`<br>`inner-wrapper`<br>`item-wrapper` | Replaced by the machine name of the field.  This is true for every instance of the field.
| `#nodeid#`    | `id`          | `outer-wrapper`<br>`title-wrapper`<br>`inner-wrapper`<br>`item-wrapper` | Replaced by the current node id.  This will change depending on the node currently being displayed.
| `#merge#`     | `class`<br>`attributes` | `outer-wrapper`<br>`title-wrapper`<br>`inner-wrapper`<br>`item-wrapper` | Replaced by any values set by other modules.  Allows preserving classes or attributes needed by other modules.
| `#zebra#`     | `class`       | `item-wrapper`  | Replaced by `odd` or `even`.
| `#delta#`     | `class`       | `item-wrapper`  | Replaced by the current item count.  So the first item would be replaced by `1`, the second by `2`, and so on.
| `#count#`     | `class`       | `item-wrapper`  | Replaced by the total number of items.  So if a field contains three items, all items would be replaced by `3`.
| `#firstlast#` | `class`       | `item-wrapper`  | Replaced by `first` if the item is the first in the list, `last` if it is the last.

# Notes
* Placeholders that are only usable in `item-wrapper` are designed to work with fields that allow multiple values, although they will work with single value fields.
* It is valid to use a placeholder in conjunction with defined values.  So `"class" : "field-item-#delta#` would render as `class="field-item-1"` for the first item and `class="field-item-2"` for the second. 
* Using a placeholder where it is not allowed or usable will result in the code being ignored.  So `"id" : "#firstlast#"` would render as `id="#firstlast#"` in the markup.
