Welcome to the Possumwood wiki pages!

Wiki pages for Possumwood are intended primarilly for tutorials and code examples. Please feel free to contribute!

**Unfortunately, this wiki page is not kept up to date with the development of the codebase - it takes a huge amount of effort to write tutorials that takes time from development. Any help would be appreciated!**

# Tutorials

## Basics

### [Lua integration](Lua-Basics)

<img src="lua.png" align="right" width="150">

This tutorial introduces the [Lua](https://en.wikipedia.org/wiki/Lua_(programming_language)) integration of Possumwood, using a simple example of an addition node.

<div style="clear: both"></div>


## OpenGL and rendering

### [GLSL turntable](Basics-of-GLSL-in-Possumwood)

<img src="opengl_01_basics.gif" align="right" width="150">

Introduces basic concepts of GLSL shaders in Possumwood, via a simple setup displaying a rotating car. Its model is loaded from an `.obj` file, converted to an OpenGL Vertex Buffer Object and displayed using a combination of a vertex and a fragment shader.

<div style="clear: both"></div>

### [Skybox](Skybox)

<img src="skybox.png" align="right" width="150">

A simple GLSL skybox setup, using fragment shader and the `background` node (based on [gluUnProject](https://www.khronos.org/registry/OpenGL-Refpages)) to render a background quad with spherically-mapped texture.

<div style="clear: both"></div>

### [Environment mapping](Environment-mapping)

<img src="envmap.png" align="right" width="150">

Environment map is a simple technique to approximate reflective surfaces in GLSL, without the need of actual raytracing. This tutorial builds on the previous Skybox tutorial, and extends it to make a teapot's material tool like polished metal.

<div style="clear: both"></div>

### [Wireframe using a geometry shader](Wireframe-using-a-Geometry-Shader)

<img src="wireframe.png" align="right" width="150">

Most implementation of OpenGL 4 remove the ability to influence the width of lines using the classical `glLineWidth` call. This tutorial describes in detail how to achieve a similar effect (and much more) using a geometry shader, by rendering each line as a camera-facing polygon strip.

<div style="clear: both"></div>

### [PN Triangles Tesselation using a geometry shader](Geometry-Shader-Tessellation-using-PN-Triangles)

<img src="pn_triangles.png" align="right" width="150">

Implementation of [Curved PN Triangles](https://alex.vlachos.com/graphics/CurvedPNTriangles.pdf) tessellation technique, presented by Alex Vlachos on GDC 2011. This method tessellates input triangles using solely their vertex positions and normals (independently of the mesh topology) in a geometry shader.

<div style="clear: both"></div>

### [Infinite ground plane using GLSL shaders](Infinite-ground-plane-using-GLSL-shaders)

<img src="ground_plane.png" align="right" width="150">

Infinite ground plane, implemented using a single polygon and simple fragment shader "raytracing" against a plane with _Y=0_.

<div style="clear: both"></div>

### [Phong reflectance model and Phong shading](Phong-Lighting-Model)

<img src="phong.png" align="right" width="150">

The [Phong reflectance model](https://en.wikipedia.org/wiki/Phong_reflection_model), and [Phong shading](https://en.wikipedia.org/wiki/Phong_shading) are two basic models of light behaviour in computer graphics. This tutorial explains their function, and provides a step-by-step implementation in GLSL, using a single orbiting light as the lightsource.


## Image manipulation

### [Image loading and display](Images-Loading-and-Display)

<img src="image_loading.png" align="right" width="150">

This tutorial introduces basic concepts of image manipulation in Possumwood, and a simple shader-based OpenGL setup to display a texture in the scene.

### [Image expressions](Image-Generation-by-Expression)

<img src="image_expr.png" align="right" width="150">

Apart from [rendering existing images loaded from a file](Images-Loading-and-Display), Possumwood can also generate and edit images using [Lua scripting](https://en.wikipedia.org/wiki/Lua_(programming_language)). In this tutorial, we explore a very simple setup which uses Lua and per-pixel expressions to generate an image.
