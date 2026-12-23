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

Primitive shapes are the fastest and most stable: wrap a crate in a cuboid and a character in a capsule, whatever the visual mesh looks like. For arbitrary shapes, use a triangle mesh for fixed scenery and a convex hull for moving objects; a triangle mesh has no inside, so a moving one behaves badly.

```javascript
import RAPIER from "@dimforge/rapier3d-compat";

await RAPIER.init();
const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });

// Vertices with every scale, rotation and parent transform baked in
function worldVertices(object) {
  object.updateWorldMatrix(true, false);
  const attribute = object.geometry.attributes.position;
  const vertices = new Float32Array(attribute.count * 3);
  const vertex = new THREE.Vector3();
  for (let i = 0; i < attribute.count; i++) {
    vertex.fromBufferAttribute(attribute, i).applyMatrix4(object.matrixWorld).toArray(vertices, i * 3);
  }
  return vertices;
}

function addScenery(root) {
  root.traverse((child) => {
    if (!child.isMesh) return;
    const { index, attributes } = child.geometry;
    const indices = index ? Uint32Array.from(index.array) : Uint32Array.from({ length: attributes.position.count }, (_, i) => i);
    world.createCollider(RAPIER.ColliderDesc.trimesh(worldVertices(child), indices));
  });
}

addScenery(mesh); // for example gltf.scene of a level

const hull = RAPIER.ColliderDesc.convexHull(worldVertices(mesh)); // null when the points span no volume
```

`RapierHelper` (`three/addons/helpers/RapierHelper.js`) draws every collider as lines: `const helper = new RapierHelper(world); scene.add(helper);`, then `helper.update()` each frame. Switch it on first when something falls through the floor.

## Forces and Movement

```javascript
import RAPIER from "@dimforge/rapier3d-compat";

await RAPIER.init();
const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });
const body = world.createRigidBody(RAPIER.RigidBodyDesc.dynamic().setTranslation(0, 5, 0));
world.createCollider(RAPIER.ColliderDesc.cuboid(0.5, 0.5, 0.5), body);

// The last argument wakes a sleeping body; without true a resting object ignores the call
body.applyImpulse({ x: 0, y: 5, z: 0 }, true); // one kick
body.addForce({ x: 2, y: 0, z: 0 }, true); // keeps pushing on every step until body.resetForces(true)
body.setLinvel({ x: 0, y: 0, z: 3 }, true);
body.setTranslation({ x: 0, y: 5, z: 0 }, true); // teleport

// Platforms and doors: move them yourself, and they push dynamic bodies
const platform = world.createRigidBody(RAPIER.RigidBodyDesc.kinematicPositionBased());
world.createCollider(RAPIER.ColliderDesc.cuboid(2, 0.1, 2), platform);
platform.setNextKinematicTranslation({ x: 0, y: 1, z: 0 }); // call before each world.step()
```

Bodies that come to rest fall asleep to save time. The addon's `setMeshVelocity()` never passes the wake flag, so call `mesh.userData.physics.body.wakeUp()` before it.

## Collision Events and Ray Casts

```javascript
import RAPIER from "@dimforge/rapier3d-compat";

await RAPIER.init();
const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });
const events = new RAPIER.EventQueue(true); // true: cleared before every step

world.createCollider(RAPIER.ColliderDesc.cuboid(5, 0.25, 5));
const body = world.createRigidBody(RAPIER.RigidBodyDesc.dynamic().setTranslation(0, 1, 0));
const ball = world.createCollider(
  RAPIER.ColliderDesc.ball(0.5).setActiveEvents(RAPIER.ActiveEvents.COLLISION_EVENTS), // opt in on one of the two
  body,
);

const meshOf = new Map([[ball.handle, mesh]]); // Rapier reports handles, so keep your own lookup

for (let i = 0; i < 60; i++) {
  world.step(events);
  events.drainCollisionEvents((handleA, handleB, started) => {
    const hit = meshOf.get(handleA) ?? meshOf.get(handleB);
    if (started && hit) console.log("contact", hit.name);
  });
}

// Ground check: from the body down, skipping the body itself
const ray = new RAPIER.Ray(body.translation(), { x: 0, y: -1, z: 0 });
const ground = world.castRay(ray, 1, true, undefined, undefined, undefined, body);
if (ground) console.log("standing, ground at", ground.timeOfImpact);
```

`setSensor(true)` on a collider description makes a trigger zone: it reports events and does not block anything.

## Character Controller

A dynamic capsule slides and tips over. Rapier's character controller moves a kinematic capsule along walls, over steps and down slopes:

```javascript
import RAPIER from "@dimforge/rapier3d-compat";

await RAPIER.init();
const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });
world.createCollider(RAPIER.ColliderDesc.cuboid(10, 0.25, 10).setTranslation(0, -0.25, 0));

const body = world.createRigidBody(RAPIER.RigidBodyDesc.kinematicPositionBased().setTranslation(0, 1, 0));
const capsule = world.createCollider(RAPIER.ColliderDesc.capsule(0.5, 0.4), body); // half height without the caps, radius
const controller = world.createCharacterController(0.02); // a small gap kept to every surface
controller.enableAutostep(0.4, 0.2, true); // step height, free width needed on top, also onto dynamic bodies
controller.enableSnapToGround(0.4); // stay on the ground going down stairs and slopes
controller.setApplyImpulsesToDynamicBodies(true); // push loose objects

const keys = new Set();
document.addEventListener("keydown", (event) => keys.add(event.code));
document.addEventListener("keyup", (event) => keys.delete(event.code));

let fallSpeed = 0;

function stepCharacter(delta) {
  fallSpeed = controller.computedGrounded() ? -0.5 : fallSpeed - 9.81 * delta; // gravity is your job here
  if (keys.has("Space") && controller.computedGrounded()) fallSpeed = 5;
  const wanted = {
    x: (Number(keys.has("KeyD")) - Number(keys.has("KeyA"))) * 4 * delta,
    y: fallSpeed * delta,
    z: (Number(keys.has("KeyS")) - Number(keys.has("KeyW"))) * 4 * delta,
  };
  controller.computeColliderMovement(capsule, wanted); // what the walls and floor allow of it
  const allowed = controller.computedMovement();
  const { x, y, z } = body.translation();
  body.setNextKinematicTranslation({ x: x + allowed.x, y: y + allowed.y, z: z + allowed.z });
  world.step();
}

renderer.setAnimationLoop(() => {
  stepCharacter(1 / 60); // use the fixed-step loop from Rapier Directly in a real app
  mesh.position.copy(body.translation());
  renderer.render(scene, camera);
});
```

## Many Bodies

Draw hundreds of equal shapes with one InstancedMesh and write the body transforms into its matrices:

```javascript
import RAPIER from "@dimforge/rapier3d-compat";

await RAPIER.init();
const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });
world.createCollider(RAPIER.ColliderDesc.cuboid(5, 0.25, 5).setTranslation(0, -1.5, 0));

const count = 300;
const balls = new THREE.InstancedMesh(new THREE.SphereGeometry(0.15, 16, 8), new THREE.MeshNormalMaterial(), count);
balls.instanceMatrix.setUsage(THREE.DynamicDrawUsage); // rewritten every frame
scene.add(balls);

const bodies = Array.from({ length: count }, () => {
  const desc = RAPIER.RigidBodyDesc.dynamic().setTranslation(Math.random() * 2 - 1, Math.random() * 6, Math.random() * 2 - 1);
  const body = world.createRigidBody(desc);
  world.createCollider(RAPIER.ColliderDesc.ball(0.15), body);
  return body;
});

const matrix = new THREE.Matrix4();
const position = new THREE.Vector3();
const quaternion = new THREE.Quaternion();
const scale = new THREE.Vector3(1, 1, 1);

renderer.setAnimationLoop(() => {
  world.step();
  bodies.forEach((body, i) => {
    position.copy(body.translation());
    quaternion.copy(body.rotation());
    balls.setMatrixAt(i, matrix.compose(position, quaternion, scale));
  });
  balls.instanceMatrix.needsUpdate = true;
  balls.computeBoundingSphere(); // or the moved instances are culled with their old bounds
  renderer.render(scene, camera);
});
```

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

For thousands of particles that only need simple motion, a TSL compute shader is far cheaper than rigid bodies: see `threejs-performance`.

## Common Mistakes

- `physics.addMesh(new THREE.Mesh(new THREE.PlaneGeometry(10, 10), material))` → `physics.addMesh(new THREE.Mesh(new THREE.BoxGeometry(10, 0.5, 10), material))`: RapierPhysics has no collider for a plane, so everything falls through; use a thin box.
- `mesh.scale.setScalar(2); physics.addMesh(mesh, 1)` → `const mesh = new THREE.Mesh(new THREE.BoxGeometry(2, 2, 2), material); physics.addMesh(mesh, 1)`: the addon reads the geometry's size and ignores the scale, so a scaled mesh sinks into the floor.
- `group.add(mesh); physics.addMesh(mesh, 1)` → `scene.add(mesh); physics.addMesh(mesh, 1)`: body positions are written to mesh.position as if it were in world space, so a transformed parent shifts the object away from its collider.
- `mesh.position.x = 5` → `physics.setMeshPosition(mesh, new THREE.Vector3(5, 1, 0))`: the next step overwrites a transform set on the mesh; move the body.
- `RAPIER.ColliderDesc.cuboid(1, 1, 1) // a 1 m box` → `RAPIER.ColliderDesc.cuboid(0.5, 0.5, 0.5)`: Rapier takes half extents.
- `body.setLinvel({ x: 0, y: 5, z: 0 })` → `body.setLinvel({ x: 0, y: 5, z: 0 }, true)`: without the wake flag a sleeping body does not move.
- `world.timestep = timer.getDelta(); world.step()` → `while (accumulator >= STEP) { world.step(); accumulator -= STEP; }`: a variable step makes the result depend on the frame rate, and a long frame destabilizes stacks.
- `const world = new RAPIER.World(gravity)` → `await RAPIER.init(); const world = new RAPIER.World(gravity)`: the compat package decodes its WebAssembly in init(), and every call before that throws.
- `physics.applyImpulse(floor, impulse)` → `physics.applyImpulse(box, impulse)`: the addon tracks only meshes added with a mass above 0, and throws for the others.

## See Also

- `threejs-geometry` - InstancedMesh and building geometry at its final size
- `threejs-interaction` - raycasting against meshes, and picking objects to push
- `threejs-loaders` - the glTF levels colliders are built from
- `threejs-performance` - GPU particles, and measuring the cost of a step
