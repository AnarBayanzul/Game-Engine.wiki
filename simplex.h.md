# Description
A small struct holding the points defining a simplex, used for GJK
# Attributes
## `dimensions`
How many points there are in the simplex, technically not a fitting name, because a single point is 0-dimensional, but this attribute will be 1. This applies for all number of points
## `newest`
The index of the point most recently added to the simplex
points are added from left to right, then looping back over to the beginning
## `squareShortest`
A float describing the squared magnitude of the shortest distance between two objects in GJK
## `points[]`
An array of `glm::vec3`, each holding positional data of points