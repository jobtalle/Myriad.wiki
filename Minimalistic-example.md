# Prerequisites
This example assumes a window with an OpenGL context is created. After window creation and context activation, the function `initialize()` is called. On every render loop iteration, `render()` is called. After calling `render()`, the buffers are swapped.

# Initialization
Before using any Myriad functionality, `myr::initialize()` must be called. This function loads all required OpenGL functions used by Myriad. After this is done, a [[renderer|Renderer]] must be instantiated. Every OpenGL context in use typically requires a renderer. This class manages all render targets, as well as the default render target of the window. If a [[render target|RenderTarget]] is instantiated, it needs a pointer to a renderer which will own and manage that render target.

# Source in C++
```cpp
void initialize()
{
  
}

void render()
{

}
```