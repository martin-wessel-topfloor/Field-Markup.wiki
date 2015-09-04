The general JSON structure will apply the specified markup to every instance of a field.  However, it is sometimes necessary to have a specific instance of a field use different markup.  For example, the `title` field may need an `<h1>` wrapper when used on as a page title, but `<h2>` when used as a teaser title.

This is where Target keys come into play.  Within a field definition it is possible to use a special key to indicate a definition that should be used in that instance: `bundle:x` and `view-mode:x` where `x` is the machine name of the targeted bundle (aka content type) or view mode.

# Notes
* `bundle` will be renamed `content-type` in future releases of the field markup module
* Both target keys will likely be changed to a more JSON structure: `"content-type: { "type-name" : { ... }}` and `"view-mode" : { "view-name" : { ... }}`
