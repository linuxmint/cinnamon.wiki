# Declaration
`const PopupMenu = imports.ui.popupMenu;`

# Objects
To use the following objects create a new instance by:  
`let instance = new PopupMenu.ObjectName(arguments);`

## PopupMenuBase (sourceActor, styleClass)
Generic menu structure upon which all menus and submenus are built. You should use a subclass of PopupMenuBase rather than PopupMenuBase itself.

* `sourceActor` - The object to which the menu is attached (may be undefined)  
* `styleClass` - The css style class to use for the menu

### Public methods
* `addAction(title, callback)` - Adds a menu item to the menu with label `title` and calls `callback` when activated  
* `addSettingsAction(title, module)` - Adds a menu item to the menu with label `title` and opens `module` in cinnamon settings when activated  
* `addCommandlineAction(title, cmd)` - Adds a menu item to the menu with label `title` and runs `cmd` as a command line command when activated  
* `isChildMenu(menu)` - Checks whether `menu` is a child of the current menu or not and returns the result  
* `addChildMenu(menu)` - Adds `menu` as a child of the current menu  
* `removeChildMenu(menu)` - Removes `menu` from the current menu if it is a child  
* `addMenuItem(menuItem, position)` - Adds `menuItem` to the menu at `position`  
* `addActor(actor)` - Add a Clutter or St actor to the menu  
* `removeAll()` - Remove all items from the menu  
* `toggle()` - Switches the menu open state on and off by calling `this.open()` or `this.close()`  
* `toggle_with_options(animate, onComplete)` - Like `toggle` but passes the respective arguments to the open/close functions  
* `destroy()` - Destroys the menu and removes all children

## PopupMenu (sourceActor, arrowAlignment, arrowSide)
A menu with outer decorations, and an arrow pointing to the object to which it is attached.  
Inherits from PopupMenuBase

* `sourceActor` - The object to which the `PopupMenu` is attached  
* `arrowAlignment` - Number specifying the placement of the arrow relative to `sourceActor` (0 is centered)  
* `arrowSide` - The side of `sourceActor` on which to draw the menu (uses e.g. St.Side.TOP)

### Public methods
* `setArrowSide(side)` - Sets the value of `arrowSide` to change it after creation  
* `setSourceAlignment(alignment)` - Sets the value of `arrowAlignment` to change it after creation  
* `open(animate)` - Sets the menu state to open, and provides animation if `animate` is set to true  
* `close(animate)` - Sets the menu state to closed, and provides animation if `animate` is set to true  