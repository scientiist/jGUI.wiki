A Button is an object that displays text, similar to a Label, but is different in that it performs actions when clicked.

## Methods

### Inherited from [Label](https://github.com/scientiist/jGUI/wiki/Label/)

_string_ **getFont**() - Returns the font of the button.

_string_ **getText**() - Returns the text that the button is displaying.

_RGBColor_ **getTextColor**() - Returns the buttons's text color.

_AlignMode_ **getTextAlign**() - Returns the AlignMode for the text. [Love2D Wiki](https://love2d.org/wiki/AlignMode)

_number_ **getTextSize**() - Returns the text size.

**setFont**(_string_ font) - Sets the font for the button.

**setText**(_string_ text) - Returns the text that the label is displaying.

**setTextColor**(_RGBColor_ color) - Sets the text color of the button.

**setTextAlign**(_AlignMode_ mode) - Returns the AlignMode for the text. [Love2D Wiki](https://love2d.org/wiki/AlignMode)

**setTextSize**(_number_ size) - Sets the text size of the button.


### Inherited from [Frame](https://github.com/scientiist/jGUI/wiki/Frame/)

_RGBColor_ **getBackgroundColor**() - Returns the background color of the object.

_number_ **getBorder**() - Returns the pixel thickness of the border.

_RGBColor_ **getBorderColor**() - Returns the color of the border.

_Vector2D_, _Vector2D_ **getSize**() - Returns the size (offset and scale) of the object.

_Vector2D_, _Vector2D_ **getPosition**() - Returns the position (offset and scale) of the object.

**setBackgroundColor**(_RGBColor_ color) - Sets the background color of the object.

**setBorder**(_number_ pixels) - Sets the pixel thickness of the border.

**setBorderColor**(_RGBColor_ color) - Sets the color of the border.

**setSize**(_Vector2D_ offset, _Vector2D_ scale) - Sets the size of the object.

**setPosition**(_Vector2D_ offset, _Vector2D_ scale) - Sets the position of the object.

### Inherited from [GUIObject](https://github.com/scientiist/jGUI/wiki/GUIObject/)

_table_ **getChildren**() - Returns all of the object's children.

_GUIObject_ **getParent**() - Returns the parent of the object.

**setParent**(GUIObject parent) - Sets the parent of the object.

## Events


**mouseDownEvent**() - Fired when the mouse clicks the GUI.

**mouseUpEvent**() - Fired when the mouse releases it's click on the GUI.

### Inherited from Frame

**mouseEnterEvent**() - Fired when the mouse moves inside the GUI.

**mouseLeaveEvent**() - Fired when the mouse moves outside of the GUI.