---
name: threejs-audio
description: "Sound in three.js: background music, positional 3D audio with falloff and direction, the browser autoplay rule, overlapping effects, filters, fades and audio-reactive visuals, on WebGL or with WebGPU and TSL. Use when adding music, sound effects or spatial audio, or driving visuals from sound."
---

# Three.js Audio

Targets three.js r188. Examples use WebGLRenderer; the WebGPU and TSL section uses WebGPURenderer.

## Quick Start

```javascript
import * as THREE from "three";

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(0, 1, 6);
camera.lookAt(0, 0, 0);

const mesh = new THREE.Mesh(new THREE.SphereGeometry(0.5, 32, 16), new THREE.MeshNormalMaterial());
scene.add(mesh);

// One listener per scene: the ears, attached to the camera
const listener = new THREE.AudioListener();
camera.add(listener);

// A sound that comes from the mesh and moves with it
const buffer = await new THREE.AudioLoader().loadAsync("sounds/engine.mp3");
const engine = new THREE.PositionalAudio(listener);
engine.setBuffer(buffer);
engine.setLoop(true);
engine.setRefDistance(2); // full volume up to 2 units away, then it falls off
mesh.add(engine);

// Browsers keep audio suspended until the user interacts with the page
const startButton = document.createElement("button");
startButton.textContent = "Start sound";
startButton.style.cssText = "position: absolute; top: 16px; left: 16px";
document.body.appendChild(startButton);
startButton.addEventListener("click", async () => {
  await listener.context.resume();
  engine.play();
  startButton.remove();
});

function animate() {
  mesh.position.x = Math.sin(performance.now() / 1000) * 4; // the sound pans as the mesh moves
  renderer.render(scene, camera); // updates the listener and source positions too
}

renderer.setAnimationLoop(animate);
```

## Global and Positional Sound

`Audio` plays at the same volume everywhere (music, interface sounds). `PositionalAudio` pans and fades with its position relative to the listener. Both share one `AudioContext`, reachable as `listener.context`.

An AudioBuffer holds the fully decoded file, so a long track costs a lot of memory. Stream music from a media element instead, and control that element rather than the Audio object: `music.setMediaElementSource(track)`, then `track.play()` (a file from another origin also needs `track.crossOrigin = "anonymous"`, or it stays silent).

## Distance and Direction

With the default inverse model the volume is `ref / (ref + rolloff * (distance - ref))`: at `refDistance` 1, a sound 10 units away plays at a tenth of its volume. Set `refDistance` to the size of the source in your scene, or sounds in a large world are barely audible.

## Overlapping Sound Effects

One Audio object plays one instance: `play()` on a sound that is already playing logs a warning and does nothing. For shots, steps or impacts, share the buffer between several objects.

## Pausing and Cleanup

Rendering stops in a hidden tab, sound does not: on `visibilitychange`, call `listener.context.suspend()` and `listener.context.resume()`.

## WebGPU and TSL

Audio does not depend on the renderer, so everything above runs unchanged with WebGPURenderer. In TSL, upload the spectrum once per frame as a small texture and read it in a node material:

```javascript
import * as THREE from "three/webgpu";
import { color, mix, step, texture, uv, vec2 } from "three/tsl";

const renderer = new THREE.WebGPURenderer({ antialias: true });
await renderer.init(); // before any other use of the renderer
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x111111); // the WebGPU canvas is transparent by default
const camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(0, 0, 4);

const listener = new THREE.AudioListener();
camera.add(listener);
const music = new THREE.Audio(listener);
music.setBuffer(await new THREE.AudioLoader().loadAsync("sounds/music.mp3"));
music.setLoop(true);
document.addEventListener("pointerdown", () => music.play(), { once: true });

const analyser = new THREE.AudioAnalyser(music, 128); // 64 bands
const spectrum = new THREE.DataTexture(analyser.data, 64, 1, THREE.RedFormat); // shares the analyser's own array

const level = texture(spectrum, vec2(uv().x, 0.5)).r; // 0 to 1 for this column
const material = new THREE.MeshBasicNodeMaterial();
material.colorNode = mix(color(0x222233), color(0x66ddff), step(uv().y, level));
scene.add(new THREE.Mesh(new THREE.PlaneGeometry(4, 1.5), material));

renderer.setAnimationLoop(() => {
  analyser.getFrequencyData(); // refills analyser.data
  spectrum.needsUpdate = true;
  renderer.render(scene, camera);
});
```

## Common Mistakes

- `shot.play(); shot.play();` → `pool.find((sound) => !sound.isPlaying)?.play()`: a playing Audio ignores a second play(), so overlapping effects need several objects that share one buffer.
- `scene.remove(mesh)` → `engine.stop(); scene.remove(mesh)`: an attached sound keeps playing after its object is removed.
- `positional.setMaxDistance(20)` → `positional.setDistanceModel("linear"); positional.setMaxDistance(20)`: the default inverse model ignores maxDistance and never becomes silent.

## See Also

- `threejs-webxr` - headsets, where positional audio follows the real head
