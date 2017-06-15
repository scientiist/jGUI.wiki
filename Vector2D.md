A Vector2D is a datatype that holds two numbers, which are generally used for holding a coordinate in 2-dimensional space, described by the X and Y axes.
Many objects within jGUI use the Vector2D object for storing position and size.

## Construction:

**Vector2D.new(_number_ x, _number_ y)** - Returns a new Vector2D with the given coordinates.

**Vector2D.add(_Vector2D_ a, _Vector2D_ b)** - Returns a new Vector2D, which is the sum of the given arguments.

**Vector2D.subtract(Vector2D a, Vector2D b)** - Returns a new Vector2D, that is the difference of the given arguments.

**Vector2D.multiply(_Vector2D_ a, _Vector2D_ b)** - Returns a new Vector2D that is the product of the given arguments.

**Vector2D.divide(_Vector2D_ a, _Vector2D_ b)** - Returns a new Vector2D which is the quotient of the given arguments.

**Vector2D.add(_Vector2D_ a, _number_ b)** - Returns a new Vector2D, which is the sum of the vector's components and the second argument.

**Vector2D.subtract(Vector2D a, _number_ b)** - Returns a new Vector2D, that is the difference of the vector's components and the second argument.

**Vector2D.multiply(_Vector2D_ a, _number_ b)** - Returns a new Vector2D that is the product of the vector's components and the second argument.

**Vector2D.divide(_Vector2D_ a, _number_ b)** - Returns a new Vector2D which is the quotient of the vector's components and the second argument.

## Properties:

**_number_ Vector2D.x** - The X-coordinate, or the 1st value.

**_number_ Vector2D.y** - The Y-coordinate, or the 2nd value.

## Usage:
```lua
local vec = Vector2D.new(5, 20)

function love.draw()
    love.graphics.line(0, 0, vec.X, vec.Y)
end
```