# Description
Abstract class for a given object in the game world
Can be used as a parent class for polymorphism
# Methods
## `GameObject(vec3 pos, quat rot, int RE, int TE, vec3 LV, vec3 AV, vec4 inputColor, bool showToScreen)`
Constructor,
RE is render element, aka index for mesh
TE is texture element, aka index for texture
LV is linear velocity
AV is angular velocity
## `~GameObject()`
Cleans up various variables in heap
## `update(float delta)`
Moves objects according to their linear and angular velocity
## `getModel()`
returns the model matrix of object, aka transformation matrix
## `getRenderElement()`
returns the render element associated with object, aka mesh
## `getTextureElement()`
returns texture element associated with object, aka texture
## `getColor()`
returns color of object
# Attributes
## `position`

## `rotation`

## `renderElement`
Used to index array of meshes in `Render` object. This will find mesh associated with this object
## `textureElement`
Used to index array of textures in `Render` object. This will find texture associated with this object
## `linearV`

## `angularV`

## `color`

# Dependencies
```C++
#include "Mesh.h"
#include "quat.h"
#include <SDL_opengl.h>
#include <glm/glm.hpp>
```