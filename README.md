WebGPU Ray Marching Scene

IFT December 2025
Alexandre HAguet

Objective

The objective of this project is to create a small 3D scene using ray marching with WebGPU.
The scene parameters must be able to be modified in real time using a user interface, without having to recompile the shader with each change.
The final scene displays a checkered floor, a sphere and a cube.
The user can explore the scene using the mouse.


Features implemented:

-Rendering is based on Signed Distance Functions for the sphere, box and floor.
-Diffuse lighting and shadows are integrated.
-Fog and gamma correction are applied to improve rendering.
-Object properties (positions, sizes, colours) are provided by a uniform buffer updated from JavaScript.
-There is also real-time modification of objects.


The graphical interface allows you to directly change:

-the position, radius and colour of the sphere
-the position, dimensions and colour of the box
-The uniform buffer is rewritten every frame, allowing you to see changes in the scene immediately.


Camera control with the mouse:

-The camera only rotates when the left mouse button is held down.
-The orientation depends on the movement of the mouse.
-The mouse wheel allows you to zoom in and out smoothly.


File structure:

-index.html  (WebGPU initialisation, rendering loop, uniform management, slider interface, mouse control.)
-raymarch_basic.wgsl  (Main fragment shader containing ray marching and lighting.)

How to run the project:

Launch a local server in the project folder:
python -m http.server 8000
Then open in a browser:
http://localhost:8000
Select the Ray Marching – Basic shader and click once on Compile.
![How it looks like](image.png)

Summary of possible interactions:

-Left click held down + movement: camera rotation
-Scroll wheel: zoom in/out
-Live modification of the sphere and box 


