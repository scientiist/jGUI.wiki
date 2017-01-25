A [Button](github.com/j0shgit/jInterface/wiki/Button/) is an object that displays text, similar to a Label, but is different in that it can be clicked.

###Construction

**Button.new()**

Creates a new Button with default properties.

##Properties

**bool Button.MouseOver**

True if the mouse is currently within the bounds of the Button.

**Vector4D Button.Dimensions**

 * Dimensions.X
 * Dimensions.Y
 * Dimensions.W
 * Dimensions.H

Sets the X and Y coordinates of the Button, as well as the width and height.


**RGBColor Button.BackgroundColor**

**RGBColor Button.TextColor**

**string Button.Text**

**number Button.FontSize**

**Font Button.Font**

###Events

**Button:MouseClicked()**

Called when the [Button](github.com/j0shgit/jInterface/wiki/Button/) is clicked.

**Button:MouseReleased()**

Called when the [Button](github.com/j0shgit/jInterface/wiki/Button/) is released.

**Button:MouseEnter()**

Called when the mouse enters the boundaries of the [Button](github.com/j0shgit/jInterface/wiki/Button/).

**Button:MouseLeave()**

Called when the mouse leaves the boundaries of the [Button](github.com/j0shgit/jInterface/wiki/Button/).

**Button:Render()**

Called when the containing Menu wants to render this button.

**Button:Update()**

Called when the containing Menu wants to update this button.

###Usage
```lua

local menu = Menu.new() --  create a containing menu
local button = Button.new() -- create a button as well

button.BackgroundColor = RGBColor.new(255, 0, 255, 0) -- creates a new RGBColor with a purple color and no transparency.
button.Size = Vector2D.new(200, 30) -- new size for the button


-- you may also redefine how this button renders
-- however, it is recommended to use the built-in methods and properties for rendering a button
function button:Render(self)

    -- set the render color to the button's color property
    love.graphics.setColor(self.BackgroundColor.R, self.BackgroundColor.G, self.BackgroundColor.B, self.BackgroundColor.Alpha)

    love.graphics.rectangle(self.Location.X, self.Location.Y, self.Size.X)

    love.graphics.setColor(self.TextColor.R, self.TextColor.G, self.TextColor.B, self.TextColor.Alpha)
    love.graphics.print(self.Text, self.Location.X, self.Location.Y)
end

menu:AddItem(button)

menu:RemoveItem(button)
```

```