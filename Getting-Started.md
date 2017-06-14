This introductory tutorial assumes competence in Lua, as well as LOVE2D.


To start using this Library, we should go ahead and set up our LOVE2D game.

```lua
function love.load()
end

function love.update(delta)
end

function love.draw()
end
```

## Using The Library

Now, we shall create the GUIContainer object...

```lua

local GUIContainer = require "jInterface/objects/GUIContainer" -- require container
local mainmenu = GUIObject() -- create a new menu
```

Inside the functions `love.draw()` and `love.update()`, we need to draw and update the menu, respectively

```lua
function love.update(delta)
    mainmenu:update(delta)
end

function love.draw()
    mainmenu:render()
end
```

We will now create a Label, as an example.

```lua
local Label = require "jInterface/objects/Label"
local Vector2D = require "jInterface/datatypes/Vector2D" -- needed for setting the size and position of the label

local foobar = Label()
-- let's give foobar some properties
foobar:setText("Foobar")
foobar:setSize(Vector2D.new(50, 50), Vector2D.new(200, 100) -- sets the Location (50, 50) and Size (200, 100) for foobar.
```

Now, we just need to add foobar to our menu, and it will render!

```lua
foobar:setParent(mainmenu)
```