# GL2D C++ Library Documentation

**Version:** 1.5.0  
**Author:** Luta Vlad  
**GitHub Repository:** [gl2d](https://github.com/meemknight/gl2d)

## Overview

GL2D is a C++ library providing functionality for 2D graphics using OpenGL. It includes features such as drawing shapes with rotation, texture transparency, text rendering with fonts and shadows, camera manipulation, shaders, Vsync control, texture atlases, frame buffer rendering, and a particle system with custom shaders.

## Dependencies

- [GLEW](https://github.com/nigels-com/glew) (or any loader of your choice)
- [GLM](https://github.com/g-truc/glm)
- [stb_image](https://github.com/nothings/stb/blob/master/stb_image.h)
- [stb_truetype](https://github.com/nothings/stb/blob/master/stb_truetype.h)

## Usage

### Initialization

```cpp
#include "gl2d.h"

int main() 
{
    gl2d::init();
    // Your code here

    gl2d::clearnup(); // Clean up before exiting if needed (the os will also do that for you)
    return 0;
}
```

## Error Handling


GL2D provides a default error function that writes to the console. You can set a custom error function using:



