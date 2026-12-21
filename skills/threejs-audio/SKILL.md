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

```javascript
const listener = new THREE.AudioListener();
camera.add(listener);
listener.setMasterVolume(0.8); // scales every sound

const loader = new THREE.AudioLoader(); // decodes whatever the browser supports: MP3 and WAV everywhere
const music = new THREE.Audio(listener);
music.setBuffer(await loader.loadAsync("sounds/music.mp3"));
music.setLoop(true);
music.setVolume(0.4); // 0 to 1; above 1 amplifies

music.play(); // after the user's first click, tap or key press
music.pause(); // play() continues from here
music.stop(); // play() starts from the beginning
music.setPlaybackRate(1.2); // changes speed and pitch together
music.setDetune(200); // in cents: 100 is one semitone
```

An AudioBuffer holds the fully decoded file, so a long track costs a lot of memory. Stream music from a media element instead, and control that element rather than the Audio object:

```javascript
const listener = new THREE.AudioListener();
camera.add(listener);

const track = document.createElement("audio");
track.src = "sounds/music.mp3";
track.loop = true;
track.crossOrigin = "anonymous"; // needed when the file comes from another origin

const music = new THREE.Audio(listener);
music.setMediaElementSource(track);
music.setVolume(0.5);
document.addEventListener("pointerdown", () => track.play(), { once: true }); // track.play(), not music.play()
```

## Distance and Direction

```javascript
import { PositionalAudioHelper } from "three/addons/helpers/PositionalAudioHelper.js";

const listener = new THREE.AudioListener();
camera.add(listener);
const speaker = new THREE.PositionalAudio(listener);
speaker.setBuffer(await new THREE.AudioLoader().loadAsync("sounds/voice.mp3"));

// "inverse" (the default) never reaches silence; "linear" fades to silence at maxDistance
speaker.setDistanceModel("linear");
speaker.setRefDistance(1); // no reduction closer than this (default 1)
speaker.setMaxDistance(20); // used only by the linear model
speaker.setRolloffFactor(1); // how fast it fades (default 1)

// Louder in front: inner angle, outer angle (degrees), volume outside the outer cone
speaker.setDirectionalCone(90, 180, 0.1);
speaker.rotation.y = Math.PI / 2; // the cone points along the object's +Z axis
mesh.add(speaker);

const helper = new PositionalAudioHelper(speaker, 2); // draws the cone, 2 units long
speaker.add(helper);
```

With the default inverse model the volume is `ref / (ref + rolloff * (distance - ref))`: at `refDistance` 1, a sound 10 units away plays at a tenth of its volume. Set `refDistance` to the size of the source in your scene, or sounds in a large world are barely audible.

## Overlapping Sound Effects

One Audio object plays one instance: `play()` on a sound that is already playing logs a warning and does nothing. For shots, steps or impacts, share the buffer between several objects:

```javascript
const listener = new THREE.AudioListener();
camera.add(listener);
const hitBuffer = await new THREE.AudioLoader().loadAsync("sounds/hit.mp3");

const pool = Array.from({ length: 8 }, () => {
  const sound = new THREE.PositionalAudio(listener);
  sound.setBuffer(hitBuffer); // the decoded samples are shared, not copied
  sound.setRefDistance(3);
  scene.add(sound);
  return sound;
});

function playHit(position) {
  const sound = pool.find((candidate) => !candidate.isPlaying) ?? pool[0];
  if (sound.isPlaying) sound.stop();
  sound.position.copy(position);
  sound.updateMatrixWorld(); // place the panner before the first sample plays
  sound.setPlaybackRate(0.9 + Math.random() * 0.2); // small pitch changes hide the repetition
  sound.play();
}

document.addEventListener("pointerdown", () => playHit(mesh.position));
```

## Filters and Fades

Every sound owns a Web Audio gain node, and accepts any Web Audio nodes as filters:

```javascript
const listener = new THREE.AudioListener();
camera.add(listener);
const music = new THREE.Audio(listener);
music.setBuffer(await new THREE.AudioLoader().loadAsync("sounds/music.mp3"));

// Muffled, as if heard through a wall
const lowPass = listener.context.createBiquadFilter();
lowPass.type = "lowpass";
lowPass.frequency.value = 600;
music.setFilter(lowPass); // setFilters([a, b]) chains several; setFilters([]) removes them

function fadeTo(sound, volume, seconds) {
  const { currentTime } = sound.context;
  sound.gain.gain.cancelScheduledValues(currentTime);
  sound.gain.gain.setValueAtTime(sound.gain.gain.value, currentTime);
  sound.gain.gain.linearRampToValueAtTime(volume, currentTime + seconds);
}

fadeTo(music, 0, 2); // silent after two seconds; call music.stop() once it ends
```

## Audio-Reactive Visuals

```javascript
const listener = new THREE.AudioListener();
camera.add(listener);
const music = new THREE.Audio(listener);
music.setBuffer(await new THREE.AudioLoader().loadAsync("sounds/music.mp3"));
music.setLoop(true);
document.addEventListener("pointerdown", () => music.play(), { once: true });

const analyser = new THREE.AudioAnalyser(music, 64); // fftSize, a power of two: gives fftSize / 2 = 32 bands

function animate() {
  const bands = analyser.getFrequencyData(); // Uint8Array, 0 to 255 per band, low frequencies first
  const bass = (bands[0] + bands[1]) / 510;
  mesh.scale.setScalar(1 + bass);
  mesh.rotation.y += analyser.getAverageFrequency() / 5000;
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(animate);
```

## Pausing and Cleanup

```javascript
const listener = new THREE.AudioListener();
camera.add(listener);
const engine = new THREE.PositionalAudio(listener);
mesh.add(engine);

// Rendering stops in a hidden tab, sound does not
document.addEventListener("visibilitychange", () => {
  if (document.hidden) listener.context.suspend();
  else listener.context.resume();
});

function removeSound(sound) {
  if (sound.isPlaying) sound.stop(); // removing the object alone leaves it playing
  sound.disconnect();
  sound.removeFromParent();
}

removeSound(engine);
```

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

- `sound.play(); // on page load` → `button.addEventListener("click", async () => { await listener.context.resume(); sound.play(); })`: browsers keep the audio context suspended until a click, tap or key press, so an early play() is silent.
- `scene.add(listener)` → `camera.add(listener)`: the listener is the ears; left in the scene it stays at the origin and panning ignores the camera.
- `const listener = new THREE.AudioListener(); // one per sound` → `new THREE.PositionalAudio(listener)`: one listener serves every sound, and all of them share a single position.
- `shot.play(); shot.play();` → `pool.find((sound) => !sound.isPlaying)?.play()`: a playing Audio ignores a second play(), so overlapping effects need several objects that share one buffer.
- `scene.remove(mesh)` → `engine.stop(); scene.remove(mesh)`: an attached sound keeps playing after its object is removed.
- `positional.setMaxDistance(20)` → `positional.setDistanceModel("linear"); positional.setMaxDistance(20)`: the default inverse model ignores maxDistance and never becomes silent.
- `music.setMediaElementSource(track); music.play()` → `music.setMediaElementSource(track); track.play()`: with a media element, stream or oscillator the Audio object has no playback control and only warns.
- `sound.setVolume(0)` → `sound.pause()`: a silent sound still advances and costs mixing time.

## See Also

- `threejs-animation` - syncing sounds with clips through the mixer's loop and finished events
- `threejs-interaction` - triggering sounds from picked objects
- `threejs-webxr` - headsets, where positional audio follows the real head
- `threejs-shaders` - more ways to use the spectrum texture
