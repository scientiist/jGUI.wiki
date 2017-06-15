Labels are objects used to display text.

## Methods

_string_ **getFont**() - Returns the font of the label.

_string_ **getText**() - Returns the text that the label is displaying.

_RGBColor_ **getTextColor**() - Returns the label's text color.

_AlignMode_ **getTextAlign**() - Returns the AlignMode for the text. [Love2D Wiki](https://love2d.org/wiki/AlignMode)

_number_ **getTextSize**() - Returns the text size.

**setFont**(_string_ font) - Sets the font for the label.

**setText**(_string_ text) - Returns the text that the label is displaying.

**setTextColor**(_RGBColor_ color) - Sets the text color of the label.

**setTextAlign**(_AlignMode_ mode) - Returns the AlignMode for the text. [Love2D Wiki](https://love2d.org/wiki/AlignMode)

**setTextSize**(_number_ size) - Sets the text size of the label.


### Inherited from [Frame](https://github.com/scientiist/jGUI/wiki/Frame/)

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

### Inherited from [Frame](https://github.com/scientiist/jGUI/wiki/Frame/)

**mouseEnterEvent**() - Fired when the mouse moves inside the GUI.

**mouseLeaveEvent**() - Fired when the mouse moves outside of the GUI.

## Usage