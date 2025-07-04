# Description
Class that is basically a Godot scene. Holds all meshes, textures, and game objects in it. Each render object has it's own shader program as well.
# Methods
## `Render(string vertFile, string fragFile, Camera* CameraIn)`
Reads vertex and fragment shader, loads them in, and also takes camera for scene
## `~Render()`

## `loadShaders(string vertFile, string fragFile)`
Internal function to read and load shaders. Used by constructor
## `addMesh(string fileName, bool bytes)`
Add mesh from given file to array of meshes
## `addMesh(Mesh* inputMesh)`
Add mesh from preloaded mesh
## `addTexture(string fileName)`

## `addTexture(Texture* inputTexture)`

## `addObject(GameObject* obj)`

## `update(float delta)`
Update and display all objects in array
# Attributes
## `objectCount`

## `meshCount`

## `textureCount`

## `program`
Index for shader program associated with this instance
## `textures[]`
Array of textures that can be used in this scene
## `meshes[]`
Array of meshes that can be used in this scene
## `objects[]`
Array of objects that are in this scene
## `camera`
Camera for this scene
# Dependencies
```C++
#include "GameObject.h"
#include "Mesh.h"
#include "Texture.h"
#include <GL/glew.h>
#include <string>
```
# Additional
`RenderCel.h` - like `Render`, but has a few extra OpenGL render settings for cel shading
