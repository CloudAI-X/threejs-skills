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

- glTF materials are PBR: MeshStandardMaterial, MeshPhysicalMaterial and MeshBasicMaterial export as they are. Other built-in materials are approximated with a warning, and a ShaderMaterial is not exported at all: the mesh comes back with a plain white default material.
- A custom shader, `onBeforeCompile` or a node graph has no place in glTF. Bake the look into textures first.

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
```

One unit is one metre in AR, so scale the model to its real size. Use MeshStandardMaterial; other materials give a warning and poor results.

## Images

The drawing buffer is cleared after the browser presents a frame, so read the canvas in the same task as the render, with no `await` between `renderer.render()` and `renderer.domElement.toBlob()`.

For a larger or exact size, resize for one frame and restore it.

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

## See Also

- `threejs-asset-pipeline` - compressing the exported glTF
- `threejs-loaders` - loading it again
