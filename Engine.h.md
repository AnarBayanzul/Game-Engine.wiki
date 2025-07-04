# Description
For external global functions, the API
Intention is for source file to remain hidden
# Functions
## `initialize()`
A function declared in Application.cpp, basically a free function for the user (game dev) to define.
## `addToRenderQueue(Render* renderObject)`
A function to add a given render object to the render queue.
## `getDeltaTime()`
Gives the amount of time that's elapsed in milliseconds
var type `size_t`
## `getDeltaSeconds()`
Gives the amount of time that's elapsed in seconds
var type `float`
# Globals
## `lastKey`
an `SDL_KeyboardEvent` variable that holds information on the last key that was pressed and its various metadata. Used for snake game.
## `Render* RenderQueue[]`
An array of pointers to render objects, each render object is basically a scene, for more read [[Render.h]]
## `int renderCount`
The number of render objects in `RenderQueue`
# Dependencies
```C++
#include "GameObject.h"
#include "Mesh.h"
#include "Texture.h"
#include "Camera.h"
#include "Node.h"

#include <GL/glew.h>
#include <string>
```