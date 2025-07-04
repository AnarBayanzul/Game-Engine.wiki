# Description
Node class for creating spatial hierarchy and frustum culling.
Uses nested spatial transforming
# Methods
## `Node()`
Creates empty node
## `Node(GameObject*)`

## `~Node()`

## `render()`
renders objects that should be rendered, and recursively calls for children, passing on transformation matrix
## `shouldRender(Camera*, glm::mat4)`
checks whether this node (and any of it's children) should be rendered due to frustum culling
## `addChild(Node*)`
adds node as child
## `popChild(int)`
removes given child
# Attributes
## `children`

## `objReference`
# Dependencies
```C++
#include <>
```