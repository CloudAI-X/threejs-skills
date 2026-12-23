# Three.js Skills for Claude Code

Skill files that give Claude Code current, verified knowledge of three.js, so the code it writes runs on the release you actually install. They leave out what Claude already knows, so they stay short.

The skills target **three.js r188** (`three@0.188`), React Three Fiber 9.8 with drei 10.7, and gltf-transform 4.5. Rendering examples use `WebGLRenderer`, directly or through React Three Fiber; the WebGPU and TSL section in every skill covers `WebGPURenderer`.

## Why

Claude Code knows three.js from its training data, which mixes many releases. A lot changed between r160 and r188: `RGBELoader` became `HDRLoader`, `Clock` gave way to `Timer`, `PostProcessing` became `RenderPipeline`, `SSAOPass`, `GTAOPass` and `SSRPass` were removed, `LightProbe` no longer lights anything, WebGL 1 support is gone, and the three.js docs now tell LLMs to use `WebGPURenderer` with TSL for custom shaders and materials. These skills give Claude Code the current API, working examples, and a Common Mistakes list of the outdated patterns models still reach for.

## Installation

With the [skills](https://skills.sh) CLI:

```bash
npx skills add cloudai-x/threejs-skills
```

With the [GitHub CLI](https://cli.github.com/) (add `--scope user` for all your projects):

```bash
gh skill install cloudai-x/threejs-skills --all --agent claude-code
```

Or manually. Claude Code loads skills from `~/.claude/skills/` (all your projects) or `.claude/skills/` (one project):

```bash
git clone https://github.com/CloudAI-X/threejs-skills.git

# all your projects
mkdir -p ~/.claude/skills && cp -r threejs-skills/skills/* ~/.claude/skills/

# or one project (run from the project root)
mkdir -p .claude/skills && cp -r threejs-skills/skills/* .claude/skills/
```

## Skills Included

| Skill                      | Covers                                                                          |
| -------------------------- | ------------------------------------------------------------------------------- |
| **threejs-fundamentals**   | Current version and import maps, renderer setup, animation loop, color, cleanup |
| **threejs-geometry**       | Merging, instancing, BatchedMesh, 3D text, pivots, points and lines on both renderers |
| **threejs-materials**      | PBR and physical materials, map color spaces, blending, stencil, node materials |
| **threejs-lighting**       | Light types and physical units, shadows, HDR environments, light probe grids    |
| **threejs-textures**       | Color spaces, UV channels, KTX2, HDR, render targets, memory                    |
| **threejs-animation**      | How the mixer fits together, track names, Bezier tracks, clip tools, TSL motion |
| **threejs-loaders**        | glTF with Draco, meshopt and KTX2, HDR, PLY, USD, cancelling, disposal          |
| **threejs-shaders**        | ShaderMaterial and RawShaderMaterial, shader chunks, TSL and node materials     |
| **threejs-postprocessing** | EffectComposer, built-in renderer effects, the WebGPU RenderPipeline            |
| **threejs-interaction**    | Raycasting, camera controls, transform gizmos, drag and box selection           |
| **threejs-performance**    | Measuring CPU and GPU time, draw calls, GPU memory, fill rate, compile stalls  |
| **threejs-react-three-fiber** | React Three Fiber 9 and a verified set of drei helpers, on WebGL or WebGPU |
| **threejs-asset-pipeline** | gltf-transform: Draco, meshopt, KTX2, WebP, and the matching loader setup      |
| **threejs-webxr**          | VR and AR sessions, controllers, hands, grabbing, teleporting, hit testing      |
| **threejs-labels**         | HTML labels, web pages on surfaces, text sprites, hiding labels behind objects |
| **threejs-physics**        | Rapier rigid bodies, model colliders, fixed steps, a character controller       |
| **threejs-audio**          | Music, positional 3D sound, the autoplay rule, audio-reactive visuals           |
| **threejs-exporters**      | glTF, STL for 3D printing, USDZ, OBJ, PLY, EXR and screenshots                  |

## How It Works

Claude Code loads a skill when your request matches its description. When you ask it to:

- create a 3D scene → `threejs-fundamentals`
- add lights and shadows → `threejs-lighting`
- load a glTF model → `threejs-loaders`
- write a custom shader or screen effect → `threejs-shaders` and `threejs-postprocessing`
- make a slow scene faster → `threejs-performance`
- build the scene with React → `threejs-react-three-fiber`
- shrink a glTF before shipping it → `threejs-asset-pipeline`
- put the scene in a headset or on a real table → `threejs-webxr`
- let objects fall, collide or walk around → `threejs-physics`

## Skill File Structure

Every skill follows the same layout:

```markdown
---
name: threejs-<topic>
description: "What the skill covers. Use when ..."
---

# Three.js <Topic>

Targets three.js r188. Examples use WebGLRenderer; the WebGPU and TSL section uses WebGPURenderer.

## Quick Start          a complete, runnable example
## <topic sections>     what changed, the traps, and short working examples
## WebGPU and TSL       the same topic under WebGPURenderer
## Common Mistakes      outdated or wrong code → the r188 fix, with the reason
## See Also             related skills
```

## Verification

The skills were checked against the published `three@0.188.0` package and the official Migration Guide, and against `@react-three/fiber@9.8.2`, `@react-three/drei@10.7.9`, `@gltf-transform/cli@4.5.1`, `gltfjsx@6.5.3` and `@dimforge/rapier3d-compat@0.21.0` where they apply:

- every three.js, React Three Fiber, drei and gltf-transform import path, and every `THREE.*` class used in an example, exists in its package
- every JavaScript block parses as an ES module, and every one written for the browser ran in headless Chrome against r188, on the renderer it targets, without an exception or a deprecation warning
- the WebXR examples ran inside sessions of an emulated headset, and exported files were loaded back and checked
- shader chunk names exist, and no removed or renamed API appears in example code
- every gltf-transform command and flag exists in the CLI, and every React Three Fiber element maps to a three.js class
- every skill was reviewed against the library source, with rendering, timing and shader claims measured where possible

If you find something that is wrong on the current release, please open an issue with the skill name, the line and the three.js version you use.

## License

MIT, see [LICENSE](LICENSE).

## Acknowledgments

- [Three.js](https://threejs.org/) - the 3D library these skills document
