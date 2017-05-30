# Prerequisites
This example assumes a window with an OpenGL context is created. After window creation and context activation, the function `initialize()` is called. On every render loop iteration, `render()` is called. After calling `render()`, the buffers are swapped.

# Initialization
Before using any Myriad functionality, `myr::initialize()` must be called. All Myriad functions live in the `myr` namespace. This function loads all required OpenGL functions used by Myriad. After this is done, a [[renderer|Renderer]] must be instantiated. Every OpenGL context in use typically requires a renderer. This class manages all render targets, as well as the default render target of the window. If a [[render target|RenderTarget]] is instantiated, it needs a pointer to a renderer which will own and manage that render target. In this example, no additional render target is instantiated; only the default render target is used.

A [[sprite|Sprite]] will be rendered at _x = 50_ and _y = 30_, this means 50 pixels from the left edge of the window and 30 pixels from the top. The sprite is instantiated and takes a pointer to a [[sprite decoder|SpriteDecoder]]. In this example, it is assumed the class `ImageDecoder` extends a sprite decoder and takes a file which it wil load. The image `mySprite.png` is loaded.

In the render loop, the screen is cleared first. This is done by fetching the default render target from the renderer, binding it, and then clearing it. The renderer was constructed with black as a clear color, so the screen will have a black background.

After the render target is bound and cleared, the draw function of the previously created sprite is called and the sprite is drawn.

Finally, the `render` function of the renderer is called. This ensures all draw calls are processed and the result will be visible after the next buffer swap.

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

  renderer->render();
}
```