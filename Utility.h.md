# Description
For hidden globals and variables (not available to game dev end user)
Has various bits and bobs
# Functions
## `parseTexture(string fileName)`
Used in `Texture.h` to load BMP file
## `parseMesh(string fileName, vector<float>& data, bool bytes)`
Parses either txt or gex files and outputs data to `data` vector, used in `Mesh.h`
Read more about mesh files in [[Export Mesh (.gex)]]
# Globals
## `delta`

## `deltaSec`
# Dependencies
```C++
#include "Mesh.h"
#include "GameObject.h"
#include "Render.h"
#include <GL/glew.h>
#include <string>
#include <chrono>
#include <SDL_surface.h>
```