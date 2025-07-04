# Description
Game engine can read meshes from a file, either a plain text .txt file or a byte-encoded, .gex file.
For plaintext, file has a space for a delimiter. See below for structure.
For byte-encoded, all data is written serially.

In `Shape.h` there is a `parseMesh()` function that takes a filename and whether it is byte-encoded, and outputs data in a form readable by `Shape` constructor. `parseMesh()`'s return value is the number of triangles in the mesh.
# Structure
- 1 Four byte `int` describing the number of triangles then,
- A series of four byte `floats`
	- The first half are positions (x, y, z) of the vertices.
		- Every 3 positions makes a triangle (9 `floats`)
	- The second half are normals (x, y, z) for each corresponding vertex in the first half.
		- 3 normal vectors for each triangle
	- UVs 
	- Four bone indices and their weights per vertex
		- 4 `int` indices, then 4 `float` weight
- 1 Four byte `int` for bone count
- A series of values
	- bone origin (x, y, z)
		- original head position of a bone (local space of mesh)
	- parent_to_this vector (x, y, z)
		- vector between head of parent and head of child
	- bone parent `int`
		- index of parent

# Python Script
Runs in Blender, exports your selected (active) mesh into either a .gex or .txt file, depending on `bytes` variable. Make sure all faces of mesh are triangulated, and also that you are selecting the mesh, and not all the faces or vertices.
Name of the script is: `game_engine_blender_custom_export.py`