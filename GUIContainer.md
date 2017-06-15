A class object for holding and displaying other GUI objects. It acts essentially as a root to a GUI.



## Usage

```lua
local rootGUI = GUIContainer()

local frame = Frame()

frame:setParent(rootGUI) -- frame will now be rendered and updated by rootGUI

```