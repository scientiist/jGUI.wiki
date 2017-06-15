## Methods

_RGBColor_ **getBackgroundColor**() - Returns the background color of the Frame.

_number_ **getBorder**() - Returns the pixel thickness of the border.

_RGBColor_ **getBorderColor**() - Returns the color of the border.

_Vector2D_, _Vector2D_ **getSize**() - Returns the size (offset and scale) of the Frame.

_Vector2D_, _Vector2D_ **getPosition**() - Returns the position (offset and scale) of the Frame.

**setBackgroundColor**(_RGBColor_ color) - Sets the background color of the Frame.

**setBorder**(_number_ pixels) - Sets the pixel thickness of the border.

**setBorderColor**(_RGBColor_ color) - Sets the color of the border.

**setSize**(_Vector2D_ offset, _Vector2D_ scale) - Sets the size of the Frame.

**setPosition**(_Vector2D_ offset, _Vector2D_ scale) - Sets the position of the Frame.

### Inherited from [GUIObject](https://github.com/scientiist/jGUI/wiki/GUIObject/)

_table_ **getChildren**() - Returns all of the object's children.

_GUIObject_ **getParent**() - Returns the parent of the object.

**setParent**(GUIObject parent) - Sets the parent of the object.

## Events

**mouseEnterEvent**() - Fired when the mouse moves into the GUI.

**mouseLeaveEvent**() - Fired when the mouse moves out of the GUI.