A [Button](github.com/j0shgit/jInterface/wiki/Button/) is an object that displays text, similar to a Label, but is different in that it can be clicked.

###Construction

###Methods


##Properties

**bool Button.MouseOver**

True if the mouse is currently within the bounds of the Button.

**Vector2D Button.Location**

**Vector2D Button.Size**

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

local menu = Menu.new()

local button = Button.new()

menu:AddItem(button)

menu:RemoveItem(button)
```

```