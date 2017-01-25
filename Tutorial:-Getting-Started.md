This introductory tutorial assumes competence in Lua, as well as LOVE2D.

##Getting Started

To start using this Library, we should go ahead and set up our LOVE2D game.

```lua
function love.load()
end

function love.update(delta)
end

function love.draw()
end
```

##Using The Library

Now, we shall create the Menu container object

```lua

local Menu = require "jInterface/Menu" -- require container
local mainmenu = Menu.new() -- create a new menu
```

Inside the functions `love.draw()` and `love.update()`, we need to draw and update the menu, respectively

```lua
function love.update(delta)
    mainmenu:Update(delta)
end

function love.draw()
    mainmenu:Render()
end
```

We will now create a Label, as an example.

```lua
local Label = require "jInterface/Labels/Label"
local Vector4D = require "jInterface/Vectors/Vector4D" -- needed for setting the Dimensions Property

local foobar = Label.new()
-- let's give foobar some properties
foobar.Text = "Foobar"
foobar.Dimensions = Vector4D.new(50, 50, 200, 100) -- sets the Location (50, 50) and Size (200, 100) for foobar.
```

Now, we just need to add foobar to our menu, and it will render!

```lua
mainmenu:AddItem(foobar)
```

##Full code

```lua

local Menu = requrie "jLuaClass/Menu"
local Label = requrie "jLuaClass/Labels/Label"
local Vector4D = require "jLuaClass/Vectors/Vector4D"

local mainmenu = Menu.new()

local foobar = Label.new()

function love.load()
    foobar.Text = "Foobar"
    foobar.Dimensions = Vector4D.new(50, 50, 200, 100) -- sets the Location (50, 50) and Size (200, 100) for foobar.
    
    mainmenu:AddItem(foobar)
end

function love.update(delta)
    mainmenu:Update(delta)
end

function love.draw()
    mainmenu:Render()
end

```