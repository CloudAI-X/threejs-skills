---
name: threejs-webxr
description: "VR and AR in three.js with WebXR: session buttons, headset camera rigs, controllers and hands, pointing, grabbing, teleporting, AR surface placement and comfort settings, on WebGL or with WebGPU and TSL. Use when building for a headset or phone AR, or handling controller or hand input."
---

# Three.js WebXR

Targets three.js r188. Examples use WebGLRenderer; the WebGPU and TSL section uses WebGPURenderer.

## Quick Start

```javascript
import * as THREE from "three";
import { XRButton } from "three/addons/webxr/XRButton.js";

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.xr.enabled = true; // a session may now take over the frame loop and the camera
document.body.appendChild(renderer.domElement);
document.body.appendChild(XRButton.createButton(renderer)); // starts AR where the device offers it, otherwise VR

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x20252b); // a plain color is dropped by itself in passthrough AR
scene.add(new THREE.HemisphereLight(0xffffff, 0x555555, 3));

const camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.05, 50);
camera.position.set(0, 1.6, 0); // the desktop view; in a session the headset sets the camera pose

// One unit is one metre, and y = 0 is the real floor
const mesh = new THREE.Mesh(
  new THREE.BoxGeometry(0.3, 0.3, 0.3),
  new THREE.MeshStandardMaterial({ color: 0x3a86ff }),
);
mesh.position.set(0, 1.4, -1);
scene.add(mesh);

function animate() {
  mesh.rotation.y += 0.01;
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(animate); // the only loop that runs inside a session
```

WebXR needs a secure context: `https://`, or `localhost` during development. On an insecure page the buttons show a message instead of starting.

## Sessions

`VRButton` starts immersive VR, `ARButton` immersive AR (with a DOM overlay and a close button), and `XRButton` tries AR first and falls back to VR. VRButton and XRButton keep the `local-floor` space, with y = 0 on the floor. ARButton switches to `local`: its origin is wherever the device was when the session started, so there y = 0 is at phone or eye height. All three take a session init object as the last argument, such as `{ optionalFeatures: ["hand-tracking"] }`.

## Moving the Player: Use a Rig

In a session the headset overwrites `camera.position` and `camera.quaternion` every frame. Put the camera and the controllers in a Group and move that. To put the player's head above a floor point, move the rig in x and z by the point minus `camera.getWorldPosition(new THREE.Vector3())` and set `rig.position.y` to the point's y; after `rig.rotateY()`, subtract from `rig.position` the shift this gives the head.

```javascript
const rig = new THREE.Group();
rig.add(camera, renderer.xr.getController(0), renderer.xr.getController(1));
scene.add(rig);
rig.position.set(0, 0, 3); // start three metres back, still on the floor
```

## Controllers

`getController(i)` follows the pointing ray, `getControllerGrip(i)` the hand holding the device. The index is a connection order, not left or right: read `handedness` from the `connected` event.

### Pointing and grabbing

```javascript
const raycaster = new THREE.Raycaster();
const grabbable = [mesh];
const controller = renderer.xr.getController(0);
scene.add(controller); // rig.add(controller) when a rig moves the player

controller.addEventListener("selectstart", () => {
  raycaster.setFromXRController(controller); // ray origin and direction from the controller
  const hit = raycaster.intersectObjects(grabbable, false)[0];
  if (hit) {
    controller.userData.held = hit.object;
    controller.attach(hit.object); // attach() keeps the world transform, so the object follows the hand
  }
});
controller.addEventListener("selectend", () => {
  if (controller.userData.held) scene.attach(controller.userData.held);
  controller.userData.held = null;
});
```

### Thumbsticks and buttons

There are no thumbstick events: read the gamepad each frame. On controllers with the standard XR mapping the stick is `axes[2]` (x) and `axes[3]` (y, forward is negative); `buttons[0]` is the trigger and `buttons[1]` the grip.

## Hands

Request the `hand-tracking` feature. A pinch fires the same `select` events as a trigger, so controller code keeps working.

## AR: Place Objects on Real Surfaces

Request the `hit-test` feature. Hit testing casts a ray from the viewer into the room and returns the real surface it meets. Take positions from it rather than from y = 0, which is not the floor with ARButton. The animation loop receives the XRFrame as its second argument.

Passthrough shows wherever nothing is drawn. A plain `scene.background` color is cleared to transparent for you, but a texture or cube background still covers the room: set it to `null` on `sessionstart`. `XREstimatedLight` (`three/addons/webxr/XREstimatedLight.js`) matches the real light when the session has the `light-estimation` feature.

## Performance and Comfort

- `renderer.xr.setFramebufferScaleFactor(0.8)` lowers the eye resolution; call it before the session starts. `renderer.xr.setFoveation(1)`, the default maximum, lowers it only at the edges and can change at any time.

## Testing Without a Headset

The `iwer` package emulates a headset in a desktop browser. Install its runtime before the button is created:

```javascript
import { XRDevice, metaQuest3 } from "iwer";

const xrDevice = new XRDevice(metaQuest3);
xrDevice.installRuntime({ forceInstall: true }); // replaces the browser's own navigator.xr
xrDevice.position.set(0, 1.6, 0); // move the head
xrDevice.controllers.right.updateButtonValue("trigger", 1); // press a button from a script
```

## WebGPU and TSL

WebGPURenderer has the same `renderer.xr` API, and node materials render in a session. Its WebGPU backend can present only in a browser that implements `XRGPUBinding`, with a session that has the `webgpu` feature; otherwise `setSession()` throws. The WebGL 2 backend has no such requirement, so force it for XR:

```javascript
import * as THREE from "three/webgpu";
import { color, mix, positionLocal } from "three/tsl";
import { VRButton } from "three/addons/webxr/VRButton.js";

const renderer = new THREE.WebGPURenderer({ antialias: true, forceWebGL: true }); // XR through the WebGL 2 backend
await renderer.init(); // before any other use of the renderer
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.xr.enabled = true;
document.body.appendChild(renderer.domElement);
document.body.appendChild(VRButton.createButton(renderer));

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x20252b);
const camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.05, 50);
camera.position.set(0, 1.6, 0);

const material = new THREE.MeshBasicNodeMaterial();
material.colorNode = mix(color(0x0044ff), color(0xff66aa), positionLocal.y.add(0.5));
const ball = new THREE.Mesh(new THREE.SphereGeometry(0.4, 32, 16), material);
ball.position.set(0, 1.4, -1.5);
scene.add(ball);

renderer.setAnimationLoop(() => renderer.render(scene, camera));
```

To use the WebGPU backend where it is available, pass `{ optionalFeatures: ["webgpu"] }` to `XRButton`, and add `setupWebGLXRFallback()` from `three/addons/webxr/WebGLXRFallback.js` to swap in a WebGL renderer everywhere else.

## Common Mistakes

- `rig.position.y = 1.6` → `rig.position.y = 0`: the default local-floor space already includes the real head height, so an eye-height offset makes the player float.
- `await renderer.xr.setSession(session); renderer.xr.setFramebufferScaleFactor(0.7)` → `renderer.xr.setFramebufferScaleFactor(0.7); await renderer.xr.setSession(session)`: the scale and the reference space type are read when the session starts; changing them later only logs a warning.
- `xrLight.lightProbe.sh` → `xrLight.lightProbe.texture`: the estimated light is a 1 × 1 × 1 probe grid that packs its harmonics into a texture; the `sh` property was removed in r188.

## See Also

- `threejs-performance` - keeping two eyes within the frame budget
- `threejs-audio` - positional sound that follows the player's head
