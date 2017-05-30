# Introduction
Myriad is an OpenGL based 2D rendering engine. OpenGL versions 3.3 and up are supported. The engine is designed to render the following objects:

* Sprites, which may be animated
* Primitives, like lines and circles
* Polygons

Myriad does not know about or enforce any file formats; the system supplies virtual classes which can be overridden to supply data to Myriad (E.G. [[SpriteDecoder|SpriteDecoder]]).

Window creation and input is up to the user; Myriad works in any window with an OpenGL context.

# Using Myriad
After [[compiling|Compiling]], `myriad.h` can be included in a project. When an OpenGL context exists, Myriad can be used to render (animated) images and primitives.

Default functionality can be overridden using custom shaders or additional OpenGL calls.