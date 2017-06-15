Labels are objects used to display text.

## Methods

**_string_ Label:getFont()** - Returns the font of the label.

**_string_ Label:getText()** - Returns the text that the label is displaying.

**_RGBColor_ Label:getTextColor()** - Returns the label's text color.

**_AlignMode_ Label:getTextAlign()** - Returns the AlignMode for the text. [Love2D Wiki](https://love2d.org/wiki/AlignMode)

**_number_ Label:getTextSize()** - Returns the text size.

**Label:setFont(_string_ font)** - Sets the font for the label.

**Label:setText(_string_ text)** - Returns the text that the label is displaying.

**Label:setTextColor(_RGBColor_ color)** - Sets the text color of the label.

**Label:setTextAlign(_AlignMode_ mode)** - Returns the AlignMode for the text. [Love2D Wiki](https://love2d.org/wiki/AlignMode)

**Label:setTextSize(_number_ size)** - Sets the text size of the label.


### Inherited from [Frame](https://github.com/scientiist/jGUI/wiki/Frame/)

_RGBColor_ **getBackgroundColor**() - Returns the background color of the Frame.

_number_ **getBorder**() - Returns the pixel thickness of the border.

_RGBColor_ **getBorderColor**() - Returns the color of the border.

_Vector2D_ **getSize**() - Returns the size of the Frame.

_Vector2D_ **getPosition**() - Returns the position of the Frame.

**setBackgroundColor**(_RGBColor_ color) - Sets the background color of the Frame.

**setBorder**(_number_ pixels) - Sets the pixel thickness of the border.

**setBorderColor**(_RGBColor_ color) - Sets the color of the border.

**setSize**(_Vector2D_ size) - Sets the size of the Frame.

**setPosition**(_Vector2D_ pos) - Sets the position of the Frame.

### Inherited from [GUIObject](https://github.com/scientiist/jGUI/wiki/GUIObject/)

_table_ **getChildren**() - Returns all of the object's children.

_GUIObject_ **getParent**() - Returns the parent of the object.

**setParent**(GUIObject parent) - Sets the parent of the object.


## Usage