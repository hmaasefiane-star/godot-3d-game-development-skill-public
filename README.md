# Godot 3D Game Development Skill

A complete, practical ChatGPT skill for planning, building, debugging, and shipping 3D games with Godot 4 and GDScript. It is designed to guide work in an existing project as well as help create a new playable prototype.

## Use the skill

Use this repository as a ChatGPT skill by providing `SKILL.md` as the skill's main instructions and keeping the `references/` directory alongside it. If your ChatGPT environment supports importing skills, package or import this folder according to that environment's skill-installation instructions. Otherwise, paste `SKILL.md` into the assistant's project instructions and include relevant reference guides when needed.

The skill targets Godot 4.x. Confirm the exact engine version and target platform before relying on version-specific APIs or rendering features.

## What it covers

- Turning a game idea into a scoped, playable vertical slice
- Godot scene architecture, GDScript conventions, resources, and signals
- Character movement, camera, interaction, combat, and gameplay state
- 3D assets, lighting, animation, UI, and accessibility
- Physics, profiling, debugging, testing, and export readiness
- Clear implementation handoffs and honest validation reporting

## Files

- [`SKILL.md`](SKILL.md) - main assistant instructions and workflow
- [`references/project-architecture.md`](references/project-architecture.md) - scene composition, ownership, data, and services
- [`references/gameplay-systems.md`](references/gameplay-systems.md) - movement, interaction, combat, signals, and UI patterns
- [`references/art-camera-and-ui.md`](references/art-camera-and-ui.md) - asset pipeline, rendering, camera comfort, and accessibility
- [`references/physics-performance-debugging.md`](references/physics-performance-debugging.md) - physics correctness, profiling, and debugging
- [`references/testing-and-delivery.md`](references/testing-and-delivery.md) - validation levels, automated tests, and exports
- [`references/feature-brief-template.md`](references/feature-brief-template.md) - reusable feature scoping template

## Scope

This repository contains assistant guidance and reference material, not a Godot game project or a compiled plugin. It intentionally avoids locking projects to one genre, renderer, or platform. Verify the current Godot documentation for APIs and settings that vary by engine version.
