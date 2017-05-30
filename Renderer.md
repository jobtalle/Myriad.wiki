| Return type | Function|
|-:|:-|
|| [`Renderer(clearColor, rect, atom)`](#renderer) |
| `void` | [`render()`](#render) |
| `Rect` | [`getRect()`](#getrect) |
| `void` | [`setRect(rect)`](#setrect) |
| `DefaultRenderTarget &` | [`getDefaultRenderTarget()`](#getdefaultrendertarget) |

# _Renderer_
Constructs a renderer, which manages all [[render targets|RenderTarget]] and represents a render system managed by Myriad.

### C++ Specification
```c++
Renderer(const Color clearColor, const Rect rect);
Renderer(const Color clearColor, const Rect rect, const unsigned char atom);
```

### Parameters
* A [[color|Color]], which is the color the default render target will clear to.
* A [[rectangle|Rect]], typically the resolution of the window.
* The minimum atoms size of the sprite atlas. This is the minimum square size a sprite will use on the texture atlas when it is active. If a sprite needs more room, it's dimensions will be a multiple of the atom size. If this parameter is not provided, Myriad will set it itself. Note that the atlas texture size will be _128 * atom_ squared; if this texture size is not supported by the driver, atom will be set to the highest value possible.

# _render_
Processes all the render calls given while [[render targets|RenderTarget]] associated with this renderer were bound. This function should be called before swapping the buffers.

### C++ Specification
```c++
void render();
```

# _getRect_
Returns a [[rectangle|Rect]] representing the size of the default render target.

### C++ Specification
```c++
Rect getRect();
```

# _setRect_
Sets the [[rectangle|Rect]] which should match the size of the window in which the render target is active.

### C++ Specification
```c++
void setRect(const Rect rect);
```

### Parameters
* A [[rectangle|Rect]] representing the size of the window.

# _getDefaultRenderTarget_
Returns a reference to the default render target on which everything will be rendered unless a custom render target is bound. This is the default framebuffer in OpenGL. Note that the default render target exposes less functionality than [[custom render targets|RenderTarget]]; setting the size of the custom render target should be done through the renderer that owns it.

### C++ Specification
```c++
DefaultRenderTarget &getDefaultRenderTarget();
```