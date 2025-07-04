# Description
Inherits from [[GameObject.h]]
Special type of game object for specifying cameras
# Methods
## `Camera()`
Produces projection matrix
## `~Camera()`

## `getProjection()`
returns projection matrix
## `calculatePlanes()`
Fills out planes array
# Attributes
Has other float values for defining projection matrix:
- FOV
- aspect ratio
- close plane
- far plane
## `projection`
A 4 by 4 matrix holding the projection matrix defining the viewing frustum
## `planes`
This variable is **initially empty** and should be filled out by `calculatePlanes()`
vectors defining the 6 planes of the viewing frustum, used for checking whether something is inside frustum and therefore culled
# Dependencies
```C++
#include <glm/glm.hpp>
#include <glm/ext.hpp>
```