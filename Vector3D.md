A [Vector3D](github.com/j0shgit/jInterface/wiki/Vector3D) is an object that holds two numbers, which are generally used for holding a coordinate in 2-Dimensional space, described by the X and Y axes.
Many objects within jInterface use the Vector3D object for storing position and size.

##Construction:

**Vector3D.new(number x, number y)**

Returns a new [Vector3D](github.com/j0shgit/jInterface/wiki/Vector3D) with the given coordinates.

**Vector3D.add(Vector3D a, Vector3D b)**

Returns a new [Vector3D](github.com/j0shgit/jInterface/wiki/Vector3D), which is the sum of the given arguments.

**Vector3D.subtract(Vector3D a, Vector3D b)**

Returns a new [Vector3D](github.com/j0shgit/jInterface/wiki/Vector3D), that is the difference of the given arguments.

**Vector3D.multiply(Vector3D a, Vector3D b)**

Returns a new [Vector3D](github.com/j0shgit/jInterface/wiki/Vector3D) that is the product of the given arguments.

**Vector3D.divide(Vector3D a, Vector3D b)**

Returns a new [Vector3D](github.com/j0shgit/jInterface/wiki/Vector3D), which is the quotient of the given arguments.



##Methods:

**Vector3D:GetMagnitude()**

Returns the magnitude of the vector.

##Properties:

**Vector3D.X**

The X-coordinate, or the 1st value.

**Vector3D.Y**

The Y-coordinate, or the 2nd value.

**Vector3D.Z**

The Z-coordinate, or the 3rd value.