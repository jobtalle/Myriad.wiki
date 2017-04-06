# Renderer

Renderer is the main class of Myriad.

```C++
class Renderer
```

## Functions


|                                       	|
|---------------------------------------	|
| [myr::Renderer::Renderer](#renderer)  	|
| [myr::Renderer::render](#render)                 	|
| [myr::Renderer::setRect](#setrect)                	|
| [myr::Renderer::getRect](#getrect)                	|
| [myr::Renderer::getDefaultRenderTarget](#getdefaultrendertarget) 	|
| [myr::Renderer::getDefaultShader](#getdefaultshader)       	|


### Renderer

The constructor is called with a `Color` and a `Rect`. The size of `rect` should correspond to the window size.

```C++
myr::Renderer::Renderer(const Color clearColor, const Rect rect)
```

### Render

TODO

```C++
void myr::Renderer::render()
```

### setRect

Used to set a new render size. Needs a [`Rect`](rect)

```C++
void myr::Renderer::setRect(const Rect rect)
```

### getRect

Returns a constant ['Rect'](rect), used by `Renderer`.

```C++
myr::Rect myr::Renderer::getRect() const
```

### getDefaultRenderTarget

Returns a reference to the default [`RenderTarget`](rendertarget).

```C++
myr::DefaultRenderTarget &myr::Renderer::getDefaultRenderTarget()
```

### getDefaultShader

Returns a reference to the default [`Shader`](shader).

```C++
myr::Shader &myr::Renderer::getDefaultShader()
```
