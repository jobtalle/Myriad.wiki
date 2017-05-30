# Prerequisites
This example assumes a window with an OpenGL context is created. After window creation and context activation, the function `initialize()` is called. On every render loop iteration, `render()` is called. After calling `render()`, the buffers are swapped.

# Initialization
Before using any Myriad functionality, `myr::initialize()` must be called. All Myriad functions live in the `myr` namespace. This function loads all required OpenGL functions used by Myriad. After this is done, a [[renderer|Renderer]] must be instantiated. Every OpenGL context in use typically requires a renderer. This class manages all render targets, as well as the default render target of the window. If a [[render target|RenderTarget]] is instantiated, it needs a pointer to a renderer which will own and manage that render target. In this example, no additional render target is instantiated; only the default render target is used.

# Source in C++
```cpp
#include "myriad.h"

myr::Renderer *renderer;
myr::Sprite *sprite;

void initialize()
{
  myr::initialize();

  renderer = new myr::Renderer(myr::Color(0, 0, 0), myr::Rect(1024, 768));
  sprite = new myr::Sprite("mySprite.png", new ImageDecoder("mySprite.png"));
}

void render()
{
  renderer->getDefaultRenderTarget().bind();
  renderer->getDefaultRenderTarget().clear();

  sprite->draw(50, 30);
}
```