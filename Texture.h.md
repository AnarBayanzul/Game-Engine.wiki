# Description
Class for storing and interacting with textures
# Methods
## `Texture(string fileName, int mipmapLevel)`
So far only bmp files of 8 bit RGBA and 8 bit RGB encoding are supported
But more encodings can easily be supported (not sure about other file types though)
## `~Texture()`
Frees image
## `getTBO()`
return TBO, which refers to the identifier used by OpenGL to find this texture
# Attributes
## `tbo`
The identifier used by OpenGL to find this texture
# Dependencies
```C++
#include <GL/glew.h>
#include <glm/glm.hpp>
#include <string>
```