# Description
A small struct added to `SoundSystem` playback vector to indicate what audio is to be played and how far along into playing you are.
# Attributes
## `startPoint`
An unisigned 8 bit pointer pointing to where the audio buffer starts
## `length`
unsigned 32 bit int indicating how much of the audio buffer is left to play
# Dependencies
```C++
#include <SDL.h>
```