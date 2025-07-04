# Description
Quaternion class used for rotations.
# Methods
## `quat(vec3 axis, float angle)`
Define a desired rotation (radians) and constructor will automatically convert to quaternion form
## `quat(vec4 direct)`
Directly define the values of the four coefficients to the quaternion
## `~quat()`

## `operator*(quat second)`
Operation overload for multiplying rotations together
## `operator*(vec3 point)`
Operation overload for applying rotation to point
## `operator mat4()`
Converting quaternion to corresponding transformation matrix
## `conjugate()`
Returns the conjugate of the quaternion (unreal component is negated)
# Attributes
## `quaternion`
# Dependencies
```C++
#include <glm/glm.hpp>
```