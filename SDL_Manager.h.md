# Description
Singleton window manager class that uses SDL.
- constructor and destructor are private
# Methods
## `SDL_Manager()`
Initializes SDL context
## `~SDL_Manager()`
Quits SDL context
## `sdl()`
Static method that returns the only instance of SDL_Manager, (because it is singleton) use `SDL_Manager::sdl()` to access all other methods and attributes of the object.
## `closeWindow(uint32_t id)`
Take in ID, iterates over list of windows until it is found, and close window. This is used when the close window button is pressed. The deactivated window is swap and popped in the array.
If the first window is closed (the window with the OpenGL context) then all other windows are closed and the program is terminated.
## `spawnWindow(const char* title, int width, int height, SDL_bool resizable)`
Creates new window with given parameters and adds to windows array. If it is the first window to be created, then it has an OpenGL context.
## `handleResize(uint32_t id)`
Whenever window is resized, this function is used to fetch new buffer for the window, because buffer is unique to the window size and has to be regenerated.
## `updateWindows()`
Updates all windows, behavior is different for the first window, because of OpenGL context, otherwise it is updated using SDL commands.
# Attributes
## `buffers[]`
An array of pointers to the frame buffer corresponding to each window, created by SDL. *i*th element of the array is the buffer for the *i*th window of the window array.
## `windows[]`
An array of pointers to the window object created by SDL.
## `context`
Pointer to the SDL_GL context, this is defined when the first window is made using `spawnWindow()`
## `count`
Is the number of active windows.
# Dependencies
```C++
#include <GL/glew.h>
#include <SDL_opengl.h>
#include <glm/ext.hpp>
#include <iostream>
```