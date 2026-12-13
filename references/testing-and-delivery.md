# Testing and Delivery

## Validation levels

Use the narrowest useful validation first, and state exactly what ran:

1. **Static checks:** inspect changed GDScript, scene/resource paths, project configuration, and input action names.
2. **Headless checks:** use the project's installed Godot executable for import and parse checks where supported by that version (for example, editor/headless startup with the project path). Do not assume one command works across all versions.
3. **Focused runtime checks:** launch the relevant scene and exercise the feature, ideally with a repeatable test scene or script.
4. **Platform checks:** validate exports, controller/touch behavior, graphics compatibility, permissions, and performance on the actual target platform.

A successful headless parse is not proof that gameplay, visuals, input, or exports work. Do not claim runtime verification unless it was performed.

## Automated tests

Use existing project test conventions. For projects without a framework, add small deterministic tests only when they cover meaningful gameplay rules. Keep tests independent of editor-only state where practical. Validate edge cases such as zero/negative configuration, repeated events, object deletion, pause/resume, and scene restart when relevant.

## Build and export

Before release, verify the target template is installed and use the project's intended export presets. Confirm application name/version, window settings, input, renderer, asset inclusion, signing/permissions if applicable, and clean startup on the target device. Exported builds should be tested independently from the editor.

## Handoff checklist

- State engine version and target assumptions.
- List changed scenes, scripts, resources, and project settings.
- Describe controls and editor setup, including any required input actions or node hierarchy.
- Report checks that passed, checks not run, and why.
- Note known limitations and the next meaningful playable milestone.
