# Description
Struct for storing information of each bone in armature, this is meant to be stored in an array
# Attributes
## `origin`
`glm::vec3` for location of head in mesh space
## `parent_to_this`
`glm::vec3` for vector from head of parent to head of current
## `parent`
int index for array for parent `boneData`