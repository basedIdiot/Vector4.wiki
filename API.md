## Constructors
***
### Vector4 Vector4.new(number x = 0, number y = 0, number z = 0, number w = 0)
Constructs a Vector 4 from the given components

## Properties
*** 
### number Vector4.X
The x-coordinate
### number Vector4.Y
The y-coordinate
### number Vector4.Z
The z-coordinate
### number Vector4.w
The w-coordinate
### number Vector4.Magnitude 
The length of the vector
### number Vector4.Unit
A copy of the vector that points in the same direction but has a magnitude of 1

## Functions
***
### Vector4 Lerp(Vector4 other)
Returns a Vector4 linearly interpolated between this Vector4 and the given goal Vector4 by the fraction alpha.

Note: the alpha value is not limited to the range [0, 1].
### number Vector4:Dot ( Vector4 other )
Returns a scalar dot product of the two vectors

### Boolean Vector4:FuzzyEq ( Vector4 other, number epsilon = 0.00001 aka 1e-5 )
Returns true if the other Vector3 falls within the epsilon radius of this Vector4.