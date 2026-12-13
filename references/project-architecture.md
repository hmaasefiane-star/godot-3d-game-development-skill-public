# Project Architecture and Scenes

## Start from a playable loop

Define the smallest repeatable loop before building infrastructure. For an action prototype this could be: spawn, move, aim, attack, receive feedback, resolve a win/lose condition, restart. Build one representative level and one representative interaction before generalizing.

A small project can begin with a structure like:

```text
res://
  project.godot
  scenes/
    main/main.tscn
    levels/arena.tscn
    player/player.tscn
    enemies/enemy.tscn
    ui/hud.tscn
  scripts/
  resources/
  art/
  audio/
  tests/
```

Adapt the layout to the project. Avoid creating folders and abstractions before there is a concrete need.

## Scene ownership

Use scenes as reusable composition units with clear boundaries. A `Player` scene should encapsulate its collision, visuals, camera rig, and local behavior. A level should compose world geometry, spawn points, lighting, and gameplay actors. A HUD should own its presentation and receive meaningful game events through signals or explicit references.

A possible player tree:

```text
Player (CharacterBody3D)
  CollisionShape3D
  VisualRoot (Node3D)
    Model (Node3D or imported scene)
  CameraPivot (Node3D)
    SpringArm3D
      Camera3D
```

Do not make node paths reaching across unrelated scenes a hidden dependency. Expose a signal, pass a reference at setup time, or move ownership to a shared parent.

## Data and services

- Use custom `Resource` classes for reusable, mostly immutable definitions such as weapons, items, enemy tuning, and level settings.
- Keep per-instance mutable state on the node or a dedicated runtime object; shared `.tres` resources may be referenced by multiple instances.
- Use autoloads sparingly for services with genuinely app-wide lifetime (for example, settings or save coordination). Keep scene/session-specific state owned by the active game/session.
- Avoid manager singletons that know every entity. Prefer groups for discovery when appropriate, typed references for stable relationships, and signals for events.

## Scene transitions and lifecycle

Make scene changes explicit and test restart/quit flows. Avoid freeing nodes while their callbacks or coroutines are still expected to use them. For async operations, check that the node is still in the tree before applying results. Keep pause behavior deliberate: process modes, input handling, audio, and UI should all match the intended pause design.

## Naming and maintainability

Use descriptive node, script, signal, and input action names. Keep scripts focused; split a script when it has multiple unrelated responsibilities, not merely because it reaches a line count. Keep editor-authored scene configuration inspectable and avoid rewriting `.tscn` files wholesale without need.

## Architecture review questions

- Is there a smallest playable path through the feature?
- Which scene owns each piece of state and behavior?
- Are reusable definitions separate from instance state?
- Are cross-scene dependencies explicit and stable?
- Can the feature be tested without booting the entire game?
- Is any abstraction justified by current reuse or complexity?
