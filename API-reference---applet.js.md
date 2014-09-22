# Declaration
`const Applet = imports.ui.applet;`

# Objects
To use the following objects create a new instance by:

`let instance = new Applet.ObjectName(arguments);`

## Applet (orientation, panelHeight, instance_id)
Creates a generic applet. Use this if you want your applet to have custom content.
    orientation - indicates whether the applet is on the top panel or the bottom (passed to main in your applet.js file)
    panelHeight - specifies the height of the panel (passed to main in your applet.js file)
    instance_id - the unique id associated with a specific applet instance (passed to main in your applet.js file)

### Public methods
`set_applet_tooltip(text)` - sets the tooltip text to 'text'

`on_applet_clicked()` - override this function to control what happens when the applet is clicked

`on_applet_added_to_panel()` - override this function to specify some action when the applet is first added to the panel

`on_applet_removed_from_panel()` - override this function to specify some action when the applet is removed from the panel

`on_orientation_changed(orientation)` - override this function to specify some action when the orientation changes

`on_panel_height_changed()` - override this function to specify some action when the panel height changes

`openAbout()` - open the applet About dialog

## IconApplet (orientation, panel_height, instance_id)
Creates an applet with just an icon in the panel
Inherits from Applet
    orientation - indicates whether the applet is on the top panel or the bottom (passed to main in your applet.js file)
    panelHeight - specifies the height of the panel (passed to main in your applet.js file)
    instance_id - the unique id associated with a specific applet instance (passed to main in your applet.js file)

### Public methods
`set_applet_icon_name(icon_name)` - specifies the full-color applet icon using an icon name

`set_applet_icon_symbolic_name(icon_name)` - specifies the symbolic applet icon using an icon name

`set_applet_icon_path(icon_path)` - specifies the full-color applet icon using a hard-coded path

`set_applet_icon_symbolic_path(icon_name)` - specifies the symbolic applet icon using a hard-coded path

## TextApplet (orientation, panel_height, instance_id)
Creates an applet with just text in the panel
Inherits from Applet
    orientation - indicates whether the applet is on the top panel or the bottom (passed to main in your applet.js file)
    panelHeight - specifies the height of the panel (passed to main in your applet.js file)
    instance_id - the unique id associated with a specific applet instance (passed to main in your applet.js file)

### Public methods
`set_applet_label(text)` - set the text that appears in the panel

## TextIconApplet (orientation, panel_height, instance_id)
Creates an applet with both icon and text in the panel
Inherits from Applet
    orientation - indicates whether the applet is on the top panel or the bottom (passed to main in your applet.js file)
    panelHeight - specifies the height of the panel (passed to main in your applet.js file)
    instance_id - the unique id associated with a specific applet instance (passed to main in your applet.js file)

### Public methods
`set_applet_label(text)` - set the text that appears in the panel

`hide_applet_icon()` - hide the icon in the panel

## AppletPopupMenu (launcher, orientation)
Creates a popup menu attached to an applet, which respects screen size, panel height, etc.
Inherits from PopupMenu.PopupMenu
    launcher - the applet to which the menu is attached
    orientation - the orientation that is passed to the applet, which tells the menu which side of the panel to draw on

## MenuItem (text, icon, callback)
Creates a menu item with an icon and text that can be added to a popup menu
Inherits from PopupMenu.PopupMenuItem
    text - the text to appear on the menu item
    icon - the icon name of the icon
    callback - the function to be called when the menu item is activated

### Public methods
`clone()` - creates a duplicate of the menu item instance

