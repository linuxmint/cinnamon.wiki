Applet and Desklet Settings Reference
==
---
Widget Types and required fields
-
###checkbox    
* type
* default
* description

A simple checkbox that controls a **`boolean`** type value
___
###entry
* type
* default
* description

A text entry field that stores a **`string`**
___
###colorchooser
* type
* default
* description

A Color button that lets you choose a RGBA color code as a **`string`**
___
###radiogroup
* type
* default
* description
* options

A group of radio buttons whose description and values are defined by `options` in *`description:value`* pairs.  Values may be **`string`** or **`number`**.  One option entry may also have a value of *`custom`*, and a text entry will be provided next to that option, to allow entering a custom value.
___
###filechooser
* type
* description
* default
* select-dir  (*optional*)
* allow-none  (*optional*)

Opens a file picker dialog to allow you to choose a filename.  If `select-dir` is `true`, it will only allow directories to be selected.  If `allow-none` is `true`, A checkbox is added, that allows you to *unset* the chosen file.  Stores as a **`string`**.
___
###iconfilechooser
* type
* description
* default

Provides a preview button and text entry field.  You can open a file dialog to pick an image-type file, or enter a registered icon name in the text field.  Stores as a **`string`**.
___
###combobox
* type
* default
* description
* options

Provides a dropdown list from which you can select from *'description:value'* pairs defined by `options`.  The values can be **`string`** or **`number`**.
___
###spinbutton
* type
* default
* min
* max
* units
* step
* description

Provides a spin button and entry for changing setting a **`number`** value.  This can be integer or floating point format.  For floating point, all values must have leading 0's.
___
###scale
* type
* default
* min
* max
* step
* description

Provides a scale widget to allow you to pick a **`number`** value between min and max, by step amount.  Integer or floating point numbers can be used.  For floating point, all values must have leading 0's.
___
###header
* type
* description

A *non-setting* widget, this provides a bold-faced label for assisting in organizing your settings
___
###separator
* type

A *non-setting* widget, this draws a horizontal separator for assisting in organizing your settings
___
###button
* type
* description
* callback

A *non-setting* widget, this provides a button, which, when clicked, activates the `callback` method in your applet.  **Note: the callback value should be a string of the method name only.  For instance, to call `this.myCallback()`, you would put "myCallback" for the callback value.**
___
###Additional Setting Options

###These fields can be added to any widget:

* `indent: true`   -   Indent the widget by one tab stop, to help with organizing your layout
* `dependency : <key>` - where *key* is the name of a **checkbox** setting.  If that checkbox setting is un-checked, this setting will be made insensitive (greyed out).
___
Binding Directions
--

    AppletSettings.BindingDirection.SYNC_ONCE
    DeskletSettings.BindingDirection.SYNC_ONCE

*  Only set the property this one time, no permanent binding is set up.  This is useful if you have a setting you wish to read at startup only, but allow it to be changed (by the user or otherwise) during runtime, and those changes not stored.
___
    AppletSettings.BindingDirection.ONE_WAY
    DeskletSettings.BindingDirection.ONE_WAY

*  Set the property at binding time, and automatically update the property and execute the callback when the setting file changes.  This is probably the most common mode.
___
    AppletSettings.BindingDirection.BIDIRECTIONAL
    DeskletSettings.BindingDirection.BIDIRECTIONAL

*  Same behavior as `BindingDirection.ONE_WAY`, but also allows the applet to update the settings file simply by changing the value of the property.
