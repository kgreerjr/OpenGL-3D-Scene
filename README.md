# OpenGL-3D-Scene

A fully navigable 3D desk environment built in C++ and OpenGL, recreated from a 2D reference image.

## Source Files

- `Source/MainCode.cpp` - Entry point and render loop
- `Source/SceneManager.cpp/.h` - Scene object placement and lighting setup
- `Source/ViewManager.cpp/.h` - Camera controls and view transformations
- Texture maps: `desk_wood.jpg`, `coffee_liquid.jpg`, `mug_ceramic.jpg`
- `reference-image.jpg` - Original 2D image the scene was built from

## About

- Recreated a real-world 3D desk environment in OpenGL using a modular architecture with SceneManager, ViewManager, ShaderManager, and ShapeMeshes components, all built from a 2D reference image.
- Implemented camera navigation, lighting models, texture mapping, and custom GLSL shader programs to achieve realistic rendering of the scene.
- Applied 3D coordinate systems, affine transformation matrices, and the OpenGL rendering pipeline to produce a fully navigable interactive scene.

## Built With

Visual Studio | C++ | OpenGL | GLEW | GLFW

## Course

CS 330 - Computational Graphics and Visualization | Southern New Hampshire University
