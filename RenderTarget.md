TODO

```C++
class RenderTarget : public DefaultRenderTarget
```

## Functions

| Public                                      	|
|---------------------------------------	|
| [myr::Renderer::RenderTarget](#RenderTarget)  |
| [myr::DefaultRenderTarget::setRect(const Rect rect)](DefaultRenderTarget#setrect)  |


### RenderTarget

The constructor is called with a [`Color`](Color) and a pointer to the [`Rederer`](Renderer).

```C++
RenderTarget(const Color clearColor, const Rect rect, Renderer *renderer)
```