|Return type|Function|
|-:|:-|
||[`RenderTarget(clearColor, rect, renderer)`](#rendertarget)|
|`void`|[`bind()`](#bind)|
|`void`|[`clear()`](#clear)|
|`void`|[`setRect(rect)`](#setrect)|
|`Rect`|[`getRect()`](#getrect)|

# _RenderTarget_
Constructs a render target, to which images and primitives can be rendered.

### C++ Specification
```c++
RenderTarget(const Color clearColor, const Rect rect, Renderer *renderer);
```

### Parameters
* A [[color|Color]], which is the color the render target will clear to.
* A [[rectangle|Rect]], which is the resolution of the render target in pixels.
* A pointer to a [[renderer|Renderer]] which will manage the render target.

# _bind_
Binds the render target, which will automatically unbind the currently bound render target. After a render target is bound, all draw operations will act on this render target.

### C++ Specification
```c++
void bind();
```

# _clear_
Clears the render target, setting every pixel on it to the previously provided clear color.

### C++ Specification
```c++
void clear();
```

# _setRect_
Sets the resolution of the render target in pixels. Note that all contents previously on the render target are lost after resizing.

### C++ Specification
```c++
void setRect(const Rect rect);
```

### Parameters
* A [[rectangle|Rect]] containing the new resolution in pixels

# _getRect_
Returns the current resolution of this render target.

### C++ Specification
```c++
Rect getRect();
```