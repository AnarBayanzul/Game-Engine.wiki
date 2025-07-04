# Description
Class representing a mesh. Also has a function to parse a file describing a mesh. Each mesh can be instanced multiple times using the `Instance` class
# Methods
## `Mesh(size_t triangleCount, vector<float>& data)`
Generates VAO (vertex attribute object) buffer and VBO (vertex buffer object) and sends position and normal data of each vertex to buffer.
Also fills `pos` and `norm` vectors with corresponding position and normal data
## `~Mesh()`
Deletes VAO and VBO.
## `getVAO()`
Returns the vertex array object associated with this mesh.
## `getVertexCount()`
Returns the number of vertices in the mesh (AKA the size of `pos` vector)
# Attributes
## `pos<>`
A vector of `glm::vec3` holding position data of each vertex in order
## `norm<>`
A vector of `glm::vec3` holding normal data of each vertex in order
## `uv<>`

## `vao`
Index for vertex attribute object
## `vbo`
Index for vertex buffer object
# Dependencies
```C++
#include <Gl/glew.h>
#include <vector>
#include <glm/glm.hpp>
```
# Additional
There is also a function that is in this header file that can read .gex or .txt mesh files and parse them into data readable by the Shape constructor:
` int parseMesh(std::string filename, std::vector<float>& date, bool bytes)`