---
name: threejs-labels
description: "Labels, tooltips and embedded HTML in three.js scenes: flat and 3D-transformed DOM overlays, canvas-text sprites, hiding labels behind objects, clicks and cleanup, on WebGL or with WebGPU and TSL. Use when adding annotations, name tags, hotspots, a web page or an iframe to a 3D scene."
---

# Three.js Labels

Targets three.js r188. Examples use WebGLRenderer; the WebGPU and TSL section uses WebGPURenderer.

## Quick Start

```javascript
import * as THREE from "three";
import { CSS2DRenderer, CSS2DObject } from "three/addons/renderers/CSS2DRenderer.js";

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// A second renderer that only positions HTML elements, laid over the canvas
const labelRenderer = new CSS2DRenderer();
labelRenderer.setSize(window.innerWidth, window.innerHeight);
labelRenderer.domElement.style.position = "absolute";
labelRenderer.domElement.style.top = "0";
labelRenderer.domElement.style.pointerEvents = "none"; // let OrbitControls and picking reach the canvas
document.body.appendChild(labelRenderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x111827);

const camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(0, 1, 5);
camera.lookAt(0, 0, 0);

const mesh = new THREE.Mesh(new THREE.SphereGeometry(1, 48, 32), new THREE.MeshNormalMaterial());
scene.add(mesh);

const element = document.createElement("div");
element.textContent = "Earth";
element.style.cssText = "color: white; font: 16px sans-serif; padding: 4px 8px; background: #0008; border-radius: 4px";

const label = new CSS2DObject(element);
label.position.set(0, 1.2, 0); // in the mesh's space, so it follows the mesh
mesh.add(label);

function animate() {
  renderer.render(scene, camera);
  labelRenderer.render(scene, camera); // after the canvas, with the same scene and camera
}

renderer.setAnimationLoop(animate);
```

On resize, call `labelRenderer.setSize(width, height)` together with `renderer.setSize(width, height)`. The CSS renderers support only 100% browser zoom.

## Which Kind of Label

| Kind | Size on screen | Hidden behind objects | Use it for |
|---|---|---|---|
| CSS2DObject | constant, in CSS pixels | no, always on top | Names, tooltips, buttons, any styled HTML |
| CSS3DObject | perspective, tilts with the scene | only with a cut-out mesh | Web pages, videos, iframes, forms on a surface |
| Sprite with a canvas texture | perspective, always faces the camera | yes | Many simple labels, labels in VR or in a recording |
| TextGeometry | real geometry | yes | Signs and logos (`threejs-geometry`) |

CSS labels are HTML on top of the canvas, so they never appear in screenshots of the canvas, in post-processing or in a VR session.

## CSS2D Labels

The overlay ignores the pointer, so set `element.style.pointerEvents = "auto"` on every label that must be clickable. Each frame the renderer writes `transform`, `display` and `z-index` on the element, so style and animate a child element inside it when you need your own transforms.

### Hide labels behind objects

HTML has no depth buffer, so test each label with a ray from the camera and fade the hidden ones:

```javascript
import { CSS2DObject } from "three/addons/renderers/CSS2DRenderer.js";

const label = new CSS2DObject(document.createElement("div"));
label.element.textContent = "Far side";
label.position.set(0, 0, -1.1);
mesh.add(label);

const occluders = [mesh]; // simple shapes: this runs for every label
const raycaster = new THREE.Raycaster();
const origin = new THREE.Vector3();
const anchor = new THREE.Vector3();

function updateOcclusion() {
  camera.getWorldPosition(origin);
  label.getWorldPosition(anchor);
  raycaster.far = origin.distanceTo(anchor) - 0.01; // ignore whatever lies behind the label
  raycaster.set(origin, anchor.sub(origin).normalize());
  const hidden = raycaster.intersectObjects(occluders, false).length > 0;
  label.element.style.opacity = hidden ? "0.15" : "1";
}

updateOcclusion(); // call it from the frame loop, or only when the camera moves
```

### Removing labels

The element leaves the page only when the CSS2DObject itself is removed. Removing its parent, or a whole model, leaves the HTML frozen on screen.

## CSS3D: HTML on a Surface

A CSS3DObject takes the full 3D transform. One CSS pixel is one world unit, so scale it down. To let meshes pass in front of the HTML, put the CSS layer under a transparent canvas and punch a hole in the canvas where the panel is: a PlaneGeometry mesh with the panel's position and size and `new THREE.MeshBasicMaterial({ color: 0x000000, opacity: 0, blending: THREE.NoBlending })`, which writes transparent pixels and depth.

The canvas on top receives every pointer event. To use the HTML, set `renderer.domElement.style.pointerEvents = "none"` and attach OrbitControls to a parent element of both layers. `CSS3DSprite` is the variant that always faces the camera. CSS3DRenderer ignores materials and geometries, and it has no occlusion of its own.

## Sprite Labels

Text drawn on a canvas and shown on a Sprite is part of the scene: it is depth-tested, post-processed and visible in VR.

`sizeAttenuation: false` on the SpriteMaterial keeps one size at any distance; `depthTest: false` with a high `renderOrder` draws the label over everything. Free a removed label with `sprite.material.map.dispose()` and `sprite.material.dispose()`.

## WebGPU and TSL

The CSS renderers never touch the GPU, so they work the same over a WebGPURenderer canvas, cut-outs included. Its canvas is transparent by default: leave `scene.background` unset when a CSS3D layer lies underneath.

```javascript
import * as THREE from "three/webgpu";
import { color, mix, uv } from "three/tsl";
import { CSS2DRenderer, CSS2DObject } from "three/addons/renderers/CSS2DRenderer.js";

const renderer = new THREE.WebGPURenderer({ antialias: true });
await renderer.init(); // before any other use of the renderer
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const labelRenderer = new CSS2DRenderer();
labelRenderer.setSize(window.innerWidth, window.innerHeight);
labelRenderer.domElement.style.cssText += "position: absolute; top: 0; pointer-events: none";
document.body.appendChild(labelRenderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x111827);
const camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(0, 0, 5);

const material = new THREE.MeshBasicNodeMaterial();
material.colorNode = mix(color(0x0044ff), color(0xff66aa), uv().y);
const mesh = new THREE.Mesh(new THREE.SphereGeometry(1, 48, 32), material);
scene.add(mesh);

const label = new CSS2DObject(document.createElement("div"));
label.element.textContent = "TSL sphere";
label.element.style.color = "white";
label.position.set(0, 1.2, 0);
mesh.add(label);

renderer.setAnimationLoop(() => {
  renderer.render(scene, camera);
  labelRenderer.render(scene, camera);
});
```

## Common Mistakes

- `scene.remove(mesh)` → `mesh.traverse((child) => child.element?.remove()); scene.remove(mesh);`: only the removed object itself is cleaned up, so a label on a removed parent stays frozen on the page.
- `element.style.display = "none"` → `label.visible = false`: the renderer rewrites `display` on every frame.

## See Also

- `threejs-react-three-fiber` - the drei Html and Text components in React
- `threejs-webxr` - VR and AR sessions, where only labels inside the scene are visible
