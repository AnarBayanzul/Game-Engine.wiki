# Description
One keyframe in an animation
Meant to be stored in array in [[Animation.h]]

# Methods
## `Keyframe()`
empty keyframe
## `Keyframe(float, int<>, quat<>)`
takes in timestamp, bone IDs and rotations to make keyframe
# Attributes
## `timeStamp`
float signifying when in animation this is,
Negative number means it is frame 0 (ideally T-pose)
## `boneTransform<vector<int, quat>>`
vector of bone IDs and their associated rotations