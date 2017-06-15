A class object for holding and displaying other GUI objects. It acts essentially as a root to a GUI.

## Methods

**_table_ GUIContainer:getChildren()** - Returns the children of the GUIContainer.

**GUIContainer:render() ** - Renders the GUIContainer and all of it's children.

**GUIcontainer:update(_number_ deltatime)** - Updates the GUIContainer and all of it's children.

## Usage

```lua
local rootGUI = GUIContainer()

local frame = Frame()

frame:setParent(rootGUI) -- frame will now be rendered and updated by rootGUI

```