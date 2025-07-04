# Description
Singleton class for managing playing audio
Right now, only supports 16 bit signed little endian, 44100 kHz, mono audio as input
Mixes mono to stereo output though.
# Methods
## `SoundSystem()`
Opens audio device and other initialization
Desires audio device with these specifications:
- Frequency: 44100
- Format: AUDIO_S16
- Channels: 2
- Samples: 4096
## `~SoundSystem()`

## `loadSound(string fileName)`
Add sound to sounds array, intended for small audio clips that will be reused a lot.
## `playSound(int index)`
Plays a sound from `sounds` vector specified by index
## `playSound(string fileName)`
Loads in brand new sound file and plays it
Intended for playing sounds that won't be used often, or maybe even once.
## `callback(void* userData, uint8* stream, int length)`
`userData` is unused
Mixes all sounds that need to be played by looping through `playback`
Then copies mix into audio stream
# Attributes
## `sounds`
Intended for various little sounds that will be reused a lot.
## `device`
ID for open device
## `playback`
Array of sounds that should be played and how far along into playing they are
## `mix`
Byte  array for mixing all playing sounds together
# Dependencies
```C++
#include "Sound.h"
#include "SoundStates.h"
#include <vector>
#include <string>
#include <SDL_audio.h>
```