# Physics, Performance, and Debugging

## Physics correctness

- Use the body type that matches ownership: `CharacterBody3D` for scripted locomotion, `RigidBody3D` for simulation-driven motion, and `StaticBody3D` for fixed collision.
- Set collision layers and masks intentionally. Document which gameplay categories occupy each bit, and test actual interactions in the running scene.
- Use simple collision shapes where possible; avoid complex concave collision for moving bodies unless the design and engine support it safely.
- Prefer physics queries or signals that match the problem. Guard overlap processing against duplicate effects and stale objects.
- Do not directly set a simulated rigid body's transform every frame; use forces, impulses, or the appropriate physics integration callbacks.

## Performance process

Measure before optimizing. Profile representative gameplay on the target hardware and renderer. Identify whether CPU, GPU, physics, scripting, draw calls, memory, or loading is the bottleneck before selecting an optimization.

Common areas to inspect:

- Excess per-frame work, repeated scene-tree searches, allocations, and signal churn.
- Too many active physics bodies, expensive collision shapes, or excessive query frequency.
- Mesh/material/light/shadow cost, overdraw, transparency, and post-processing.
- Large textures, meshes, audio, and avoidable runtime resource duplication.
- Scene loading, asset import, and shader compilation stalls.

Use batching, visibility ranges, occlusion, level-of-detail, pooling, or reduced update rates only when profiling supports the change and correctness remains intact. Pooling can add lifecycle bugs; do not introduce it by default.

## Debugging workflow

1. Reproduce the issue with minimal steps and record engine version, renderer, platform, and relevant scene.
2. Read the full error and warning output; inspect the actual scene tree, node paths, resource UIDs/paths, input actions, and physics layers.
3. Reduce to a minimal test scene or script if the failure spans many systems.
4. Fix the source of the failure; do not silence parser/runtime errors with broad catches or empty fallbacks.
5. Re-run the same reproduction and a nearby regression case.

Use Godot's debugger, remote scene tree, profiler, monitor panels, and visible collision shapes where useful. Distinguish parse errors from runtime, import, rendering, and platform-specific failures.

## Robustness checks

- Missing optional nodes/resources are handled explicitly and report actionable errors.
- Required resources fail clearly rather than producing a success-shaped empty state.
- Async work cannot mutate an object after it has left the tree.
- Pausing and scene changes do not leave active gameplay timers or physics behavior unintentionally running.
- Performance claims are based on measurements, not intuition alone.
