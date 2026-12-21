---
name: threejs-exporters
description: "Saving three.js content to files in the browser: glTF and GLB, STL for 3D printing, USDZ for iPhone AR, OBJ, PLY, HDR render targets and screenshots, with downloads, on WebGL or with WebGPU and TSL. Use when exporting a model, a configurator result, a printable part or an image of the scene."
---

# Three.js Exporters

Targets three.js r188. Examples use WebGLRenderer; the WebGPU and TSL section uses WebGPURenderer.

## Quick Start

```javascript
import * as THREE from "three";
import { GLTFExporter } from "three/addons/exporters/GLTFExporter.js";

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x20252b);
scene.add(new THREE.HemisphereLight(0xffffff, 0x555555, 3));
const camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(2, 2, 4);
camera.lookAt(0, 0, 0);

const mesh = new THREE.Mesh(
  new THREE.TorusKnotGeometry(0.8, 0.25, 128, 24),
  new THREE.MeshStandardMaterial({ color: 0xd9915b, roughness: 0.4 }),
);
mesh.name = "Knot"; // names survive the export
scene.add(mesh);

function download(data, filename, type = "application/octet-stream") {
  const link = document.createElement("a");
  link.href = URL.createObjectURL(new Blob([data], { type }));
  link.download = filename;
  link.click();
  setTimeout(() => URL.revokeObjectURL(link.href), 10000); // after the browser has read it
}

const button = document.createElement("button");
button.textContent = "Download GLB";
button.style.cssText = "position: absolute; top: 16px; left: 16px";
document.body.appendChild(button);
button.addEventListener("click", async () => {
  const glb = await new GLTFExporter().parseAsync(mesh, { binary: true }); // an ArrayBuffer
  download(glb, "knot.glb", "model/gltf-binary");
});

function animate() {
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(animate);
```

Export the object you mean, not the whole `scene`: lights, helpers and gizmos would go along with it.

## Which Format

| Exporter | Result | Keeps | Use it for |
|---|---|---|---|
| GLTFExporter | `parseAsync()` → ArrayBuffer (`binary: true`) or a JSON object | hierarchy, PBR materials, textures, skins, morphs, animation, instancing | Everything that should load again |
| STLExporter | `parse()` → DataView (`binary: true`) or string | triangles only | 3D printing |
| USDZExporter | `parseAsync()` → Uint8Array | standard PBR materials and textures | AR Quick Look on iPhone and iPad |
| OBJExporter | `parse()` → string | positions, normals, UVs and material names, no material file | Old tools |
| PLYExporter | `parse()` → ArrayBuffer (`binary: true`) or string | vertices with colors, merged into one mesh | Scans and point clouds |

All of them live in `three/addons/exporters/`. Only GLTFExporter writes the instances of an InstancedMesh; the others write its geometry once.

## glTF Options

```javascript
import { GLTFExporter } from "three/addons/exporters/GLTFExporter.js";

const spin = new THREE.AnimationClip("spin", 2, [
  new THREE.QuaternionKeyframeTrack(".quaternion", [0, 1, 2], [0, 0, 0, 1, 0, 1, 0, 0, 0, 0, 0, -1]),
]);
mesh.userData.partNumber = "A-113"; // written to the node's extras, back in userData after loading

const glb = await new GLTFExporter().parseAsync(mesh, {
  binary: true, // false (the default) returns the glTF JSON as an object, with the buffers embedded
  animations: [spin], // clips are exported only when you pass them
  onlyVisible: true, // the default: invisible objects are left out
  maxTextureSize: 2048, // scale larger textures down
});
console.log(glb.byteLength);
```

- glTF materials are PBR: MeshStandardMaterial, MeshPhysicalMaterial and MeshBasicMaterial export as they are. Other built-in materials are approximated with a warning, and a ShaderMaterial is not exported at all: the mesh comes back with a plain white default material.
- A custom shader, `onBeforeCompile` or a node graph has no place in glTF. Bake the look into textures first.
- Compress afterwards, not in the browser: `threejs-asset-pipeline` shows the gltf-transform commands for Draco, meshopt and KTX2.

Compressed (KTX2) textures cannot be read back directly, so give the exporter the matching texture utilities; without them it throws:

```javascript
import { GLTFExporter } from "three/addons/exporters/GLTFExporter.js";
import * as WebGLTextureUtils from "three/addons/utils/WebGLTextureUtils.js";

const exporter = new GLTFExporter().setTextureUtils(WebGLTextureUtils);
const glb = await exporter.parseAsync(mesh, { binary: true });
```

## STL for 3D Printing

STL stores triangles without units. Slicers read the numbers as millimetres and expect Z up, while three.js scenes are usually in metres with Y up:

```javascript
import { STLExporter } from "three/addons/exporters/STLExporter.js";

function toPrintableSTL(object) {
  const root = new THREE.Group();
  root.add(object.clone()); // leave the original alone
  root.scale.setScalar(1000); // metres to millimetres
  root.rotation.x = Math.PI / 2; // Y up to Z up
  root.updateMatrixWorld(true); // the exporter writes matrixWorld as it finds it
  return new STLExporter().parse(root, { binary: true });
}

const stl = toPrintableSTL(mesh);
console.log(stl.byteLength); // pass the DataView straight to a Blob
```

The exporter includes invisible meshes, so remove what should not be printed. It writes the surface as it is: a printable part also has to be closed, without holes or overlapping shells.

## USDZ for AR Quick Look

```javascript
import { USDZExporter } from "three/addons/exporters/USDZExporter.js";

const usdz = await new USDZExporter().parseAsync(mesh, {
  quickLookCompatible: true,
  maxTextureSize: 1024, // the default
});

// On iOS a link with rel="ar" that contains an image opens the AR viewer
const link = document.createElement("a");
link.rel = "ar";
link.href = URL.createObjectURL(new Blob([usdz], { type: "model/vnd.usdz+zip" }));
link.appendChild(document.createElement("img"));
link.click();
```

One unit is one metre in AR, so scale the model to its real size. Use MeshStandardMaterial; other materials give a warning and poor results.

## OBJ and PLY

```javascript
import { OBJExporter } from "three/addons/exporters/OBJExporter.js";
import { PLYExporter } from "three/addons/exporters/PLYExporter.js";

mesh.updateMatrixWorld(true); // both write world-space vertices
const obj = new OBJExporter().parse(mesh); // text
const ply = new PLYExporter().parse(mesh, undefined, { binary: true, littleEndian: true });
console.log(obj.length, ply.byteLength);
```

## Images

The drawing buffer is cleared after the browser presents a frame, so read the canvas in the same task as the render:

```javascript
function screenshot() {
  renderer.render(scene, camera);
  return new Promise((resolve) => renderer.domElement.toBlob(resolve, "image/png")); // no await before toBlob
}

const png = await screenshot();
console.log(png.size);
```

For a larger or exact size, resize for one frame and restore it:

```javascript
async function screenshotAt(width, height) {
  const size = renderer.getSize(new THREE.Vector2());
  const pixelRatio = renderer.getPixelRatio();
  const { aspect } = camera;

  renderer.setPixelRatio(1);
  renderer.setSize(width, height, false); // false: keep the CSS size of the canvas
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
  renderer.render(scene, camera);
  const blob = new Promise((resolve) => renderer.domElement.toBlob(resolve, "image/png"));

  renderer.setPixelRatio(pixelRatio);
  renderer.setSize(size.x, size.y, false);
  camera.aspect = aspect;
  camera.updateProjectionMatrix();
  renderer.render(scene, camera);
  return blob;
}

const poster = await screenshotAt(1920, 1080);
console.log(poster.size);
```

A render target exports as HDR data, for compositing or as an environment map:

```javascript
import { EXRExporter } from "three/addons/exporters/EXRExporter.js";

const target = new THREE.WebGLRenderTarget(1024, 1024, { type: THREE.HalfFloatType });
renderer.setRenderTarget(target);
renderer.render(scene, camera);
renderer.setRenderTarget(null);

const exr = await new EXRExporter().parse(renderer, target, { type: THREE.HalfFloatType }); // a Uint8Array, linear colors
console.log(exr.byteLength);
```

`KTX2Exporter` takes the same `(renderer, target)` pair and writes an uncompressed KTX2 file.

## WebGPU and TSL

The exporters read CPU-side geometry and materials, so they work with WebGPURenderer too. Node slots are not exported: a material whose look comes from `colorNode` loses it, so set the classic properties or bake a texture. For compressed textures pass `WebGPUTextureUtils` from `three/addons/utils/WebGPUTextureUtils.js` to `setTextureUtils()`.

```javascript
import * as THREE from "three/webgpu";
import { GLTFExporter } from "three/addons/exporters/GLTFExporter.js";
import { EXRExporter } from "three/addons/exporters/EXRExporter.js";

const renderer = new THREE.WebGPURenderer({ antialias: true });
await renderer.init(); // before any other use of the renderer
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x20252b); // the WebGPU canvas is transparent by default
scene.add(new THREE.HemisphereLight(0xffffff, 0x555555, 3));
const camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(0, 0, 4);
const mesh = new THREE.Mesh(new THREE.SphereGeometry(1, 48, 32), new THREE.MeshStandardMaterial({ color: 0xd9915b }));
scene.add(mesh);

renderer.setAnimationLoop(() => renderer.render(scene, camera));

const glb = await new GLTFExporter().parseAsync(mesh, { binary: true });

const target = new THREE.RenderTarget(512, 512, { type: THREE.HalfFloatType }); // not WebGLRenderTarget
renderer.setRenderTarget(target);
renderer.render(scene, camera);
renderer.setRenderTarget(null);
const exr = await new EXRExporter().parse(renderer, target, { type: THREE.HalfFloatType });
console.log(glb.byteLength, exr.byteLength);
```

## Common Mistakes

- `exporter.parse(scene, (glb) => save(glb))` → `const glb = await exporter.parseAsync(mesh, { binary: true })`: without `binary: true` the result is a JSON object, and the callback form hides errors unless you pass onError.
- `new GLTFExporter().parseAsync(mesh, { binary: true })` → `new GLTFExporter().parseAsync(mesh, { binary: true, animations: gltf.animations })`: clips live outside the object, so they are lost unless passed in.
- `new STLExporter().parse(mesh, { binary: true })` → `mesh.updateMatrixWorld(true); new STLExporter().parse(mesh, { binary: true })`: STL, OBJ and PLY write matrixWorld as it stands, which is stale for an object moved or created since the last render.
- `mesh.visible = false; new STLExporter().parse(scene)` → `mesh.removeFromParent(); new STLExporter().parse(scene)`: STLExporter also writes invisible meshes, unlike GLTFExporter.
- `await loadLogo(); renderer.domElement.toBlob(save)` → `await loadLogo(); renderer.render(scene, camera); renderer.domElement.toBlob(save)`: the drawing buffer is already cleared in a later task, so the image comes out empty; render again right before reading.
- `new THREE.WebGLRenderer({ preserveDrawingBuffer: true })` → `renderer.render(scene, camera); renderer.domElement.toBlob(save)`: preserving the buffer can slow down every frame, and it is not needed when the read follows the render.
- `new Blob([JSON.stringify(glb)])` → `new Blob([glb], { type: "model/gltf-binary" })`: a GLB is binary data; only the non-binary glTF object needs JSON.stringify.
- `import { GLTFExporter } from "three/examples/jsm/exporters/GLTFExporter.js"` → `import { GLTFExporter } from "three/addons/exporters/GLTFExporter.js"`: the examples/jsm specifier does not resolve under the import map three.js documents.

## See Also

- `threejs-asset-pipeline` - compressing the exported glTF
- `threejs-loaders` - loading it again
- `threejs-materials` - the PBR materials that survive the export
- `threejs-textures` - render targets
