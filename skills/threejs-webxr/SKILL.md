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

`VRButton` starts immersive VR, `ARButton` immersive AR (with a DOM overlay and a close button), and `XRButton` tries AR first and falls back to VR. VRButton and XRButton keep the `local-floor` space, with y = 0 on the floor. ARButton switches to `local`: its origin is wherever the device was when the session started, so there y = 0 is at phone or eye height. All three take a session init object:

```javascript
import { VRButton } from "three/addons/webxr/VRButton.js";

renderer.xr.enabled = true;
renderer.xr.setReferenceSpaceType("local-floor"); // the default: origin on the floor; set it before the session starts
document.body.appendChild(VRButton.createButton(renderer, { optionalFeatures: ["hand-tracking"] }));

renderer.xr.addEventListener("sessionstart", () => console.log(renderer.xr.getSession().enabledFeatures));
renderer.xr.addEventListener("sessionend", () => console.log("back on the page"));
```

For your own button, request the session inside the click handler (browsers require a user gesture) and hand it to the renderer:

```javascript
const button = document.createElement("button");
button.textContent = "Enter VR";
document.body.appendChild(button);
button.disabled = !(await navigator.xr?.isSessionSupported("immersive-vr"));

button.addEventListener("click", async () => {
  const session = await navigator.xr.requestSession("immersive-vr", {
    requiredFeatures: ["local-floor"], // the reference space three.js asks for by default
    optionalFeatures: ["hand-tracking"],
  });
  await renderer.xr.setSession(session);
});
```

## Moving the Player: Use a Rig

In a session the headset overwrites `camera.position` and `camera.quaternion` every frame. Put the camera and the controllers in a Group and move that:

```javascript
const rig = new THREE.Group();
rig.add(camera, renderer.xr.getController(0), renderer.xr.getController(1));
scene.add(rig);
rig.position.set(0, 0, 3); // start three metres back, still on the floor

const head = new THREE.Vector3();

// Put the player's head above a floor point, wherever they stand in their room
function teleport(point) {
  camera.getWorldPosition(head);
  rig.position.x += point.x - head.x;
  rig.position.z += point.z - head.z;
  rig.position.y = point.y;
}

// Turn in place: rotate the rig, then cancel the shift this gives the head
function snapTurn(angle) {
  const before = camera.getWorldPosition(new THREE.Vector3());
  rig.rotateY(angle);
  rig.position.add(before.sub(camera.getWorldPosition(head)));
}
```

Teleporting and snap turns are the comfortable defaults; smooth movement makes many people motion sick, so offer it as an option.

## Controllers

`getController(i)` follows the pointing ray, `getControllerGrip(i)` the hand holding the device. The index is a connection order, not left or right: read `handedness` from the `connected` event.

```javascript
import { XRControllerModelFactory } from "three/addons/webxr/XRControllerModelFactory.js";

const modelFactory = new XRControllerModelFactory(); // fetches the model of the real device from a CDN

for (const index of [0, 1]) {
  const controller = renderer.xr.getController(index);
  scene.add(controller); // or rig.add(controller) when a rig moves the player

  const ray = new THREE.Line(
    new THREE.BufferGeometry().setFromPoints([new THREE.Vector3(), new THREE.Vector3(0, 0, -3)]),
    new THREE.LineBasicMaterial({ color: 0xffffff }),
  );
  controller.addEventListener("connected", (event) => {
    controller.userData.input = event.data; // the XRInputSource: handedness, targetRayMode, gamepad, hand
    if (event.data.targetRayMode === "tracked-pointer") controller.add(ray);
  });
  controller.addEventListener("disconnected", () => controller.remove(ray));
  controller.addEventListener("selectstart", () => console.log("trigger or pinch"));
  controller.addEventListener("squeezestart", () => console.log("grip"));

  const grip = renderer.xr.getControllerGrip(index);
  grip.add(modelFactory.createControllerModel(grip));
  scene.add(grip);
}
```

`select` fires on the completed trigger press or pinch; `selectstart` and `selectend` bracket it, and `squeeze` works the same way.

### Pointing and grabbing

```javascript
const raycaster = new THREE.Raycaster();
const grabbable = [mesh];
const controller = renderer.xr.getController(0);
scene.add(controller);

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

```javascript
const timer = new THREE.Timer();
timer.connect(document);
const rig = new THREE.Group();
rig.add(camera);
scene.add(rig);

const forward = new THREE.Vector3();

function animate() {
  timer.update();
  const delta = timer.getDelta();
  for (const source of renderer.xr.getSession()?.inputSources ?? []) {
    const stickY = source.gamepad?.axes[3] ?? 0;
    if (source.handedness !== "left" || Math.abs(stickY) < 0.15) continue; // dead zone
    camera.getWorldDirection(forward).setY(0).normalize(); // walk where the head looks, on the floor
    rig.position.addScaledVector(forward, -stickY * 2 * delta); // 2 metres per second
  }
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(animate);
```

## Hands

Request the `hand-tracking` feature. A pinch fires the same `select` events as a trigger, so controller code keeps working.

```javascript
import { XRHandModelFactory } from "three/addons/webxr/XRHandModelFactory.js";

const handFactory = new XRHandModelFactory();
for (const index of [0, 1]) {
  const hand = renderer.xr.getHand(index);
  hand.add(handFactory.createHandModel(hand, "mesh")); // "mesh" loads from a CDN; "spheres" and "boxes" draw the joints
  hand.addEventListener("pinchstart", (event) => console.log(event.handedness, "pinch"));
  scene.add(hand);
}
// hand.joints["index-finger-tip"] is a Group that follows that joint once the hand is tracked
```

## AR: Place Objects on Real Surfaces

Hit testing casts a ray from the viewer into the room and returns the real surface it meets. Take positions from it rather than from y = 0, which is not the floor with ARButton. The animation loop receives the XRFrame as its second argument:

```javascript
import { ARButton } from "three/addons/webxr/ARButton.js";

renderer.xr.enabled = true;
document.body.appendChild(ARButton.createButton(renderer, { requiredFeatures: ["hit-test"] }));

const reticle = new THREE.Mesh(
  new THREE.RingGeometry(0.08, 0.1, 32).rotateX(-Math.PI / 2),
  new THREE.MeshBasicMaterial({ color: 0xffffff }),
);
reticle.matrixAutoUpdate = false; // its matrix comes straight from the hit pose
reticle.visible = false;
scene.add(reticle);

let hitTestSource = null;
renderer.xr.addEventListener("sessionstart", async () => {
  const session = renderer.xr.getSession();
  const viewerSpace = await session.requestReferenceSpace("viewer");
  hitTestSource = await session.requestHitTestSource({ space: viewerSpace });
});
renderer.xr.addEventListener("sessionend", () => {
  hitTestSource = null;
  reticle.visible = false;
});

const controller = renderer.xr.getController(0); // a screen tap on phones, a trigger or pinch on headsets
controller.addEventListener("select", () => {
  if (reticle.visible) mesh.position.setFromMatrixPosition(reticle.matrix);
});
scene.add(controller);

function animate(time, frame) {
  if (frame && hitTestSource) {
    const [hit] = frame.getHitTestResults(hitTestSource);
    reticle.visible = hit !== undefined;
    if (hit) reticle.matrix.fromArray(hit.getPose(renderer.xr.getReferenceSpace()).transform.matrix);
  }
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(animate);
```

Passthrough shows wherever nothing is drawn. A plain `scene.background` color is cleared to transparent for you, but a texture or cube background still covers the room: set it to `null` on `sessionstart`. `XREstimatedLight` (`three/addons/webxr/XREstimatedLight.js`) matches the real light when the session has the `light-estimation` feature.

## Performance and Comfort

- A session renders the scene once per eye at the headset's refresh rate, so draw calls count double. `threejs-performance` covers merging, instancing and LOD.
- `renderer.xr.setFramebufferScaleFactor(0.8)` lowers the eye resolution; call it before the session starts. `renderer.xr.setFoveation(1)`, the default maximum, lowers it only at the edges and can change at any time.
- `antialias: true` matters more here than on a monitor, because each pixel covers more of the view.
- Never move the player's view without their input, and keep interfaces in the scene: page HTML is invisible in VR.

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

- `requestAnimationFrame(animate)` → `renderer.setAnimationLoop(animate)`: a session delivers frames only through its own loop, which setAnimationLoop hooks into, so a window loop freezes in the headset.
- `camera.position.set(0, 0, 5)` → `rig.position.set(0, 0, 5)`: the headset overwrites the camera pose every frame, so move a parent Group that holds the camera.
- `scene.add(renderer.xr.getController(0))` → `rig.add(renderer.xr.getController(0))`: with a moving rig, controllers left in the scene stay behind at the old position.
- `rig.position.y = 1.6` → `rig.position.y = 0`: the default local-floor space already includes the real head height, so an eye-height offset makes the player float.
- `mesh.position.set(0, 0, -1); // on the floor, with ARButton` → `mesh.position.setFromMatrixPosition(reticle.matrix)`: ARButton uses the local space, whose origin is the device's starting position, so the object floats at eye height; place it on a hit-test result.
- `raycaster.setFromCamera(pointer, camera)` → `raycaster.setFromXRController(controller)`: there is no mouse in a session; the ray comes from the controller or hand.
- `const rightController = renderer.xr.getController(1)` → `controller.addEventListener("connected", (event) => { controller.userData.hand = event.data.handedness; })`: indices follow connection order, so either hand can be 0.
- `renderer.vr.enabled = true` → `renderer.xr.enabled = true`: WebVR support is gone, and so is WEBVR.js; the button classes live in three/addons/webxr/.
- `await renderer.xr.setSession(session); renderer.xr.setFramebufferScaleFactor(0.7)` → `renderer.xr.setFramebufferScaleFactor(0.7); await renderer.xr.setSession(session)`: the scale and the reference space type are read when the session starts; changing them later only logs a warning.
- `new THREE.WebGPURenderer({ antialias: true })` → `new THREE.WebGPURenderer({ antialias: true, forceWebGL: true })`: on the WebGPU backend setSession() throws unless the session has the webgpu feature.
- `xrLight.lightProbe.sh` → `xrLight.lightProbe.texture`: the estimated light is a 1 × 1 × 1 probe grid that packs its harmonics into a texture; the `sh` property was removed in r188.

## See Also

- `threejs-interaction` - raycasting, and the mouse and touch controls for the page view
- `threejs-performance` - keeping two eyes within the frame budget
- `threejs-loaders` - the glTF models you place in a session
- `threejs-audio` - positional sound that follows the player's head
- `threejs-lighting` - lights and environments for the virtual objects
