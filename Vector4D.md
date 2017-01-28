A [Vector4D](github.com/j0shgit/jInterface/wiki/Vector4D) is an object that holds two numbers, which are generally used for holding a coordinate in 2-Dimensional space, described by the X and Y axes.
Many objects within jInterface use the Vector4D object for storing position and size.

##Construction:

**Vector4D.new(number x, number y, number z, number W)**

Returns a new [Vector4D](github.com/j0shgit/jInterface/wiki/Vector4D) with the given coordinates.

**Vector4D.add(Vector4D a, Vector4D b)**

Returns a new [Vector4D](github.com/j0shgit/jInterface/wiki/Vector4D), which is the sum of the given arguments.

**Vector4D.subtract(Vector4D a, Vector4D b)**

Returns a new [Vector4D](github.com/j0shgit/jInterface/wiki/Vector4D), that is the difference of the given arguments.

**Vector4D.multiply(Vector4D a, Vector4D b)**

Returns a new [Vector4D](github.com/j0shgit/jInterface/wiki/Vector4D) that is the product of the given arguments.

**Vector4D.divide(Vector4D a, Vector4D b)**

Returns a new [Vector4D](github.com/j0shgit/jInterface/wiki/Vector4D), which is the quotient of the given arguments.



##Methods:

**Vector4D:GetMagnitude()**

Returns the magnitude of the vector.

##Properties:

**Vector4D.X**

The X-coordinate, or the 1st value.

**Vector4D.Y**

The Y-coordinate, or the 2nd value.

**Vector4D.Z**

The Z-coordinate, or the 3rd value.

**Vector4D.W**

The W-coordinate, or the 4th value.

##Usage:
```lua
local vec = Vector4D.new(100, 100, 300, 400)

function love.draw()
    love.graphics.rectangle(vec.X, vec.Y, vec.Z, vec.W)
end
```