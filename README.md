# WebGL 3D Articulated Model & Procedural Animation

**[Live Demo — View the 3D Scene in Your Browser](https://marialenakrxl.github.io/webgl-3d-articulated-dog/)**

A low-level 3D graphics and animation application built from scratch using **WebGL**, custom **GLSL shaders**, and **`gl-matrix`**. Developed as a semester project for the *Computer Graphics* course at the University of West Attica, the scene renders an articulated 3D dog constructed from transformed unit cubes, featuring UV texture mapping, interactive orbital camera controls, and multi-joint procedural animations.

## Technical Highlights & Graphics Pipeline
* **Custom Shaders & Rendering Pipeline:** Written with raw WebGL API calls, custom vertex/fragment GLSL shaders, indexed vertex buffers (`gl.drawElements`), depth testing, and mipmapped 2D textures.
* **Hierarchical Matrix Transformations:** Implements local-to-world transformation hierarchies (`uModelTransform`, `uPerspectiveViewTransform`) with custom pivot translations for independent limb, tail, and head articulation.
* **Complex Multi-Part Animations:**
  * **Wheelie ("Souza"):** Separates hind legs/paws as static ground anchors while rotating the torso, front legs, neck, head, ears, and tail around a hind-leg pivot axis.
  * **Parametric Elongation ("Lagoniko"):** Two-phase procedural geometry reconstruction that sequentially extends leg height along the Z-axis and torso length along the Y-axis while dynamically recalculating attachment offsets for the neck, head, ears, and tail to preserve structural cohesion (plus a hidden multi-cycle Easter egg).
  * **Diagonal Gait ("Opisthen"):** Synchronizes alternating diagonal leg pairs with continuous backward world-space translation.
  * **Individual Joint & Roll Controls:** Interactive mouse-wheel articulation for the tail, head, individual hind legs, and a full-body roll (*Play Dead*).
* **Interactive Camera System:** Supports 8 preset isometric viewpoints, adjustable field-of-view (`viewAngle`) and distance, continuous orbital animation, and click-and-drag mouse orbit/elevation controls.

## Tech Stack
* **Graphics API:** WebGL 1.0, GLSL (Vertex & Fragment Shaders)
* **Math & Debugging:** `gl-matrix` (`mat4` transformations), `webgl-debug.js`
* **Frontend:** HTML5 Canvas, Vanilla JavaScript

## How to Run Locally
Because WebGL loads local image textures (dog_body.jpg, dog_head.png, sky.jpg, floor.png), serve the folder via a local HTTP server to avoid browser CORS restrictions:

1. python -m http.server 8000
2. Then open http://localhost:8000 in your browser.

## Repository Structure
```text
webgl-3d-articulated-dog/
│
├── index.html          # Main HTML, GLSL shaders, WebGL setup & animation logic
├── gl-matrix-min.js    # 3D matrix and vector math library
├── webgl-debug.js      # WebGL context debugging wrapper
├── dog_body.jpg        # Body & limb texture
├── dog_head.png        # Multi-face UV-mapped head texture atlas
├── sky.jpg             # Skybox cube texture
├── floor.png           # Ground plane texture
└── README.md
