# Description
Class for storing loaded audio
# Methods
## `Sound(string fileName)`
loads audio into buffer
## `~Sound()`
unloads audio
# Attributes
## `audio_buf`
Pointer for beginning of audio buffer, depending on `spec` this buffer might not be encoded as a byte wide. (e.g. if the format is 16 bit, you need to combine two elements of array into one entry.)
## `audio_len`
Length of the audio buffer in bytes
## `spec`
`SDL_AudioSpec` variable that specifies how to audio is encoded, including frequency, channels, samples, and format
Format specifies whether they are signed or unsigned, little or big endian, and whether they are 8, 16, or more bits.
# Dependencies
```C++
#include <string>
#include <SDL.h>
```