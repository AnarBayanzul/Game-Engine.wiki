# Description
This is the base element of the uniform grid for checking for collisions
# Attributes
## `min`
`glm::vec3` for axis aligned minimum for box defining tile.
## `max`
`glm::vec3` for axis aligned maximum for box defining tile.
## `obj[]`
array of game objects pointers for the game objects that are in this tile
this array is limited by MAXOBJECTSPERTILE
## `objCount`
int for the number of objects in tile