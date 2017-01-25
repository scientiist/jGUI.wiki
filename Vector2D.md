A [Vector2D](github.com/j0shgit/jInterface/wiki/Vector2D) is an object that holds two numbers, which are generally used for holding a coordinate in 2-Dimensional space, described by the X and Y axes.
Many objects within jInterface use the Vector2D object for storing position and size.

###Construction:

**Vector2D.new(number x, number y)**

Returns a new [Vector2D](github.com/j0shgit/jInterface/wiki/Vector2D) with the given coordinates.

**Vector2D.add(Vector2D a, Vector2D b)**

Returns a new [Vector2D](github.com/j0shgit/jInterface/wiki/Vector2D), which is the sum of the given arguments.

**Vector2D.subtract(Vector2D a, Vector2D b)**

Returns a new [Vector2D](github.com/j0shgit/jInterface/wiki/Vector2D), that is the difference of the given arguments.

**Vector2D.multiply(Vector2D a, Vector2D b)**

Returns a new [Vector2D](github.com/j0shgit/jInterface/wiki/Vector2D) that is the product of the given arguments.

**Vector2D.divide(Vector2D a, Vector2D b)**

Returns a new [Vector2D](github.com/j0shgit/jInterface/wiki/Vector2D), which is the quotient of the given arguments.



###Methods:

**Vector2D:GetMagnitude()**

Returns the magnitude of the vector.

###Properties:

**Vector2D.X**

The X-coordinate, or the 1st value.

**Vector2D.Y**

The Y-coordinate, or the 2nd value.

###Usage:
```lua
local vec = Vector2D.new(5, 20)

function love.draw()
    love.graphics.line(0, 0, vec.X, vec.Y)
end
```