# Gameplay Systems and GDScript Patterns

## Character movement

For a scripted 3D character, `CharacterBody3D` provides collision-aware movement. Read input into a direction, transform it relative to the camera or character as appropriate, set horizontal velocity, apply gravity while airborne, then call `move_and_slide()` in `_physics_process(delta)`. `velocity` is in units per second; do not pre-multiply it by delta for `move_and_slide()`.

A controller should define behavior for acceleration, deceleration, air control, jump buffering/coyote time if desired, slope handling, and camera-relative orientation. Keep those rules separate enough to tune without rewriting the movement loop. Confirm input action names exist in Project Settings or define them in the project.

## Camera and aim

Separate camera orientation from body orientation if the design needs independent look and movement. Clamp vertical pitch, avoid rotating a physics body unexpectedly, and define how aim direction is converted into a world ray. Apply sensitivity and inversion settings consistently. Test keyboard/mouse, controller, and camera collision if supported.

## Interaction

Use an explicit interaction range and target selection rule. `RayCast3D` is useful for focused first-person interaction; an `Area3D` can detect nearby candidates, with a separate priority rule for which object is selected. Interactables should expose a small consistent contract (commonly a method or signal) rather than having the player branch on every concrete object type. Add clear feedback for valid and invalid targets.

## Combat and health

Separate hit detection, damage rules, and presentation. Define units and whether damage is applied once per hit, per second, or per projectile. Prevent duplicate hits from repeated overlap callbacks when that is not intended. Validate target lifetime before applying delayed effects. Use signals for health changes and defeat events; keep UI and effects as listeners rather than embedding them in the health model.

## Reusable data

Represent tunable definitions as resources when designers need to reuse or edit them in the Inspector. Keep runtime mutation out of shared resource assets unless duplication is deliberate. Provide defaults that produce a valid playable result, and validate exported references early with useful errors.

## Signals and state

Use signals for meaningful state transitions (health changed, item collected, objective completed). Avoid emitting every frame when a state-change event is enough. For finite-state behavior, use explicit named states and well-defined entry/exit transitions; avoid a large collection of interacting booleans. Keep input, simulation, and animation responsibilities coordinated but not tangled.

## UI and feedback

Update UI on changes rather than polling all gameplay state each frame. Keep gameplay authority in gameplay nodes and display state in UI. Include feedback for hit, pickup, interactability, damage, success, and failure as the feature requires. Ensure important information is conveyed through more than color alone.

## Implementation checklist

- Input actions are defined and support remapping where appropriate.
- Physics logic runs in physics callbacks; presentation-only work runs in frame callbacks.
- Delta is applied exactly once to manually integrated motion.
- Scene references and signal connections match the actual scene tree.
- Restart, death, pause, and object deletion do not leave stale connections or state.
- Tunable values have meaningful units, ranges, and defaults.
