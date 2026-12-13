# 3D Art, Camera, Lighting, and UI

## Rendering choices

Confirm the target platform and chosen Godot renderer before relying on advanced features. Godot 4 projects commonly use Forward+, Mobile, or Compatibility rendering; feature availability and performance differ. Treat visual settings as a budget, not a checklist. Verify current engine documentation for version-specific rendering options.

## Asset pipeline

Keep imported source assets organized and preserve reproducible import settings. Prefer glTF for common 3D interchange when the asset pipeline supports it. Check scale, orientation, materials, animation tracks, skeletons, and collision separately after import. Use simplified collision meshes rather than expensive render meshes when practical. Avoid committing generated exports or large caches unless the project policy requires them.

## Lighting and materials

Establish readability and mood with a small number of intentional lights. Consider shadow cost, light count, material complexity, transparency, and screen-space effects. Use baked lighting where the scene and target platforms benefit; use dynamic lighting where gameplay demands it. Avoid assuming that editor appearance is identical to every target device.

## Camera comfort

- Tune field of view, camera height, follow smoothing, and collision to the game and platform.
- Avoid abrupt camera snaps unless the mechanic intentionally uses them.
- Make head bob, shake, motion blur, and camera sway adjustable or removable when they may cause discomfort.
- Test camera clipping against geometry and ensure the camera does not reveal inaccessible spaces.
- For third-person cameras, test shoulder swaps, tight corridors, occlusion, and collision recovery.

## Animation

Keep animation state transitions understandable and avoid letting animation overwrite authoritative gameplay state. Use root motion only when its impact on collision and networking (if relevant) is intentional. Test imported animation names and retargeting in the target Godot version.

## UI and accessibility

Use a consistent viewport and scaling strategy. Test multiple aspect ratios, window sizes, controller navigation, text legibility, and safe areas for target devices. Provide remappable controls and settings for sensitivity, audio, subtitles, and comfort features when in scope. Use icons/text/shape in addition to color to communicate critical state.

## Visual review

For any visual feature, inspect it in the actual game view: normal gameplay, edge cases, pause/menu states, different camera angles, and target resolution. Report when screenshots or runtime inspection were unavailable rather than inferring success from a successful script parse.
