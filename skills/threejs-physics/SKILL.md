---
name: threejs-physics
description: "Physics for three.js with Rapier: rigid bodies, colliders from meshes and models, fixed-step loops with interpolation, instanced bodies, forces, collision events, ray casts and character movement, on WebGL or with WebGPU and TSL. Use when objects should fall, collide, be pushed, or walk on a level."
---

# Three.js Physics

Targets three.js r188. Examples use WebGLRenderer; the WebGPU and TSL section uses WebGPURenderer.

## Quick Start

three.js has no physics engine of its own. The `RapierPhysics` addon wraps Rapier for simple scenes: it loads the engine from a CDN, steps it 60 times a second and writes the results to the meshes.

```javascript
import * as THREE from "three";
import { RapierPhysics } from "three/addons/physics/RapierPhysics.js";

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0xbfd1e5);
scene.add(new THREE.HemisphereLight(0xffffff, 0x888888, 3));
const camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(0, 4, 10);
camera.lookAt(0, 0, 0);

const physics = await RapierPhysics();

const floor = new THREE.Mesh(new THREE.BoxGeometry(10, 0.5, 10), new THREE.MeshStandardMaterial({ color: 0x777777 }));
floor.position.y = -1;
scene.add(floor);
physics.addMesh(floor); // mass 0, the default: a fixed body

for (let i = 0; i < 20; i++) {
  const box = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.6, 0.6), new THREE.MeshStandardMaterial({ color: 0x3a86ff }));
  box.position.set(Math.random() * 2 - 1, 1 + i * 0.8, Math.random() * 2 - 1);
  scene.add(box);
  physics.addMesh(box, 1, 0.3); // mass in kg, restitution (bounciness)
}

function animate() {
  renderer.render(scene, camera); // the addon has already moved the meshes
}

renderer.setAnimationLoop(animate);
```

What the addon does and does not do:

- Shapes come from `mesh.geometry`: Box, RoundedBox, Sphere, Icosahedron (as a ball), Cylinder and Capsule geometries, and a plain BufferGeometry as a triangle mesh. Any other type, PlaneGeometry included, logs "Unsupported geometry type" and gets no body.
- It ignores `mesh.scale` and every parent transform: build geometry at its final size and add the meshes directly to the scene.
- `addMesh(mesh, mass, restitution, friction, linearDamping, angularDamping)`, or set `mesh.userData.physics = { mass: 1 }` and call `physics.addScene(scene)`.
- An InstancedMesh works too: one body per instance, starting from the instance positions only, not their rotation or scale.
- `physics.world` and `physics.RAPIER` expose the engine for everything else, and `mesh.userData.physics.body` is the Rapier body.
- There is no pause and no dispose: its timer runs until the page closes. Use Rapier directly when you need either.

## Rapier Directly

For anything beyond a demo, install `@dimforge/rapier3d-compat` and own the loop. The world advances in fixed steps, and rendering interpolates between the last two, so motion stays smooth at any refresh rate and the simulation does not depend on the frame rate:

```javascript
import RAPIER from "@dimforge/rapier3d-compat";

await RAPIER.init(); // loads the WebAssembly module; nothing else works before it
const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 }); // metres, kilograms, seconds

world.createCollider(RAPIER.ColliderDesc.cuboid(5, 0.25, 5).setTranslation(0, -1.25, 0)); // half extents; no body = fixed

const STEP = 1 / 60; // the world's default timestep
const tracked = [];

function addDynamic(object, colliderDesc) {
  const body = world.createRigidBody(
    RAPIER.RigidBodyDesc.dynamic()
      .setTranslation(object.position.x, object.position.y, object.position.z)
      .setRotation(object.quaternion),
  );
  world.createCollider(colliderDesc, body);
  tracked.push({
    object,
    body,
    previousPosition: object.position.clone(),
    previousQuaternion: object.quaternion.clone(),
    position: object.position.clone(),
    quaternion: object.quaternion.clone(),
  });
  return body;
}

mesh.position.y = 2;
addDynamic(mesh, RAPIER.ColliderDesc.ball(1).setRestitution(0.6));

const timer = new THREE.Timer();
timer.connect(document);
let accumulator = 0;

function animate() {
  timer.update();
  accumulator += Math.min(timer.getDelta(), 0.1); // never try to catch up more than 0.1 s

  while (accumulator >= STEP) {
    world.step();
    for (const item of tracked) {
      item.previousPosition.copy(item.position);
      item.previousQuaternion.copy(item.quaternion);
      item.position.copy(item.body.translation());
      item.quaternion.copy(item.body.rotation());
    }
    accumulator -= STEP;
  }

  const alpha = accumulator / STEP;
  for (const item of tracked) {
    item.object.position.lerpVectors(item.previousPosition, item.position, alpha);
    item.object.quaternion.slerpQuaternions(item.previousQuaternion, item.quaternion, alpha);
  }
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(animate);
```

Remove an object with `world.removeRigidBody(body)`, which also removes its colliders, and drop its `tracked` entry. `world.free()` releases the whole simulation.

## Colliders from Models

Primitive shapes are the fastest and most stable: wrap a crate in a cuboid and a character in a capsule, whatever the visual mesh looks like. For arbitrary shapes, use a triangle mesh for fixed scenery and a convex hull for moving objects; a triangle mesh has no inside, so a moving one behaves badly. Rapier knows nothing of three.js transforms: bake `object.matrixWorld` into the vertices of fixed scenery, but only the scale into a moving body's hull, because the body itself carries position and rotation.

`RapierHelper` (`three/addons/helpers/RapierHelper.js`) draws every collider as lines: `const helper = new RapierHelper(world); scene.add(helper);`, then `helper.update()` each frame. Switch it on first when something falls through the floor.

## Sleeping Bodies

Bodies that come to rest fall asleep to save time. The addon's `setMeshVelocity()` never passes the wake flag, so call `mesh.userData.physics.body.wakeUp()` before it.

## Collision Events and Ray Casts

Contacts are reported only after an opt-in: call `setActiveEvents(RAPIER.ActiveEvents.COLLISION_EVENTS)` on one of the two collider descriptions, step with `world.step(events)`, where `events` is a `new RAPIER.EventQueue(true)`, then read them with `events.drainCollisionEvents((handleA, handleB, started) => { ... })`. `world.castRay(new RAPIER.Ray(origin, direction), maxDistance, true, undefined, undefined, undefined, bodyToSkip)` returns a hit with its `timeOfImpact`, or null.
`setSensor(true)` on a collider description makes a trigger zone: it reports events and does not block anything.

## Character Controller

A dynamic capsule slides and tips over. Rapier's character controller moves a kinematic capsule along walls, over steps and down slopes: `world.createCharacterController(0.02)`, then `computeColliderMovement(collider, wanted)`, and pass `body.translation()` plus `computedMovement()` to `body.setNextKinematicTranslation()` before `world.step()`; gravity is your job there.

## Other Engines

`JoltPhysics` (`three/addons/physics/JoltPhysics.js`) offers the same `addScene`, `addMesh`, `setMeshPosition` and `setMeshVelocity` on the Jolt engine. `AmmoPhysics` needs the Ammo script loaded globally first.

## WebGPU and TSL

Physics runs on the CPU and only writes object transforms, so all of the above works with WebGPURenderer. Pick geometry-shaped colliders, not shader output: the engine never sees `positionNode` displacement.

```javascript
import * as THREE from "three/webgpu";
import { color, mix, positionWorld } from "three/tsl";
import { RapierPhysics } from "three/addons/physics/RapierPhysics.js";

const renderer = new THREE.WebGPURenderer({ antialias: true });
await renderer.init(); // before any other use of the renderer
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x111827); // the WebGPU canvas is transparent by default
const camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(0, 3, 9);
camera.lookAt(0, 0, 0);

const physics = await RapierPhysics();
const floor = new THREE.Mesh(new THREE.BoxGeometry(8, 0.5, 8), new THREE.MeshBasicNodeMaterial({ color: 0x334155 }));
floor.position.y = -1.5;
scene.add(floor);
physics.addMesh(floor);

const material = new THREE.MeshBasicNodeMaterial();
material.colorNode = mix(color(0x0044ff), color(0xffaa33), positionWorld.y.add(1).div(4)); // colored by height
const balls = new THREE.InstancedMesh(new THREE.SphereGeometry(0.2, 16, 8), material, 200);
const matrix = new THREE.Matrix4();
for (let i = 0; i < balls.count; i++) {
  balls.setMatrixAt(i, matrix.setPosition(Math.random() * 2 - 1, Math.random() * 8, Math.random() * 2 - 1));
}
scene.add(balls);
physics.addMesh(balls, 1, 0.5); // one body per instance

renderer.setAnimationLoop(() => renderer.render(scene, camera));
```

## Common Mistakes

- `mesh.position.x = 5` → `physics.setMeshPosition(mesh, new THREE.Vector3(5, 1, 0))`: the next step overwrites a transform set on the mesh; move the body.
- `body.setLinvel({ x: 0, y: 5, z: 0 })` → `body.setLinvel({ x: 0, y: 5, z: 0 }, true)`: without the wake flag a sleeping body does not move.
- `const world = new RAPIER.World(gravity)` → `await RAPIER.init(); const world = new RAPIER.World(gravity)`: the compat package decodes its WebAssembly in init(), and every call before that throws.
- `physics.applyImpulse(floor, impulse)` → `physics.applyImpulse(box, impulse)`: the addon tracks only meshes added with a mass above 0, and throws for the others.

## See Also

- `threejs-performance` - GPU particles
