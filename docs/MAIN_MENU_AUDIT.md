# Main Menu Audit

## Current implementation

The current `ui/start_screen.json` uses a Bedrock UI modification:

- Namespace: `start`
- Target control collection: `start_screen_content.controls`
- Operation: `insert_front`
- Injected control: `elon_menu_bg_a`
- Texture reference: `textures/ui/elon_menu_bg`
- Size: `110% × 108%`
- Anchoring: centered
- Layer: `-10`

The referenced image exists at `textures/ui/elon_menu_bg.png`.

## Current limitations

The override currently injects a background image only. It does not create a custom navigation layout, branded button states, a side information panel, or additional menu sections. The presence of an image override is not evidence that the full menu has been redesigned.

## Approved redesign direction

The approved identity is **Premium Gold**:

1. Use near-black and graphite surfaces as the foundation.
2. Use metallic gold sparingly for primary emphasis, focus, and selection.
3. Keep the composition cinematic and uncluttered.
4. Retain the existing background asset until a replacement is reviewed and approved.
5. Preserve vanilla navigation actions, focus order, controller behavior, and accessibility.
6. Keep English and Persian localization paths available.
7. Avoid adding controls or properties that have not been verified against Bedrock 1.19.50.

## Compatibility gate

The project targets Minecraft Bedrock 1.19.50. UI JSON must be checked against the exact vanilla UI definitions for that version. A syntactically valid JSON file is not proof that the game accepts its control schema.

Newer vanilla UI files must not be copied into this pack without a version-specific compatibility review.

## Next implementation checks

- Locate and inspect the vanilla 1.19.50 start-screen control tree and action bindings.
- Confirm supported properties, namespaces, and inheritance patterns for injected controls.
- Implement visual changes in small, reversible commits.
- Validate JSON and referenced assets.
- Test the pack in Minecraft Bedrock 1.19.50 before calling the menu complete.

Gameplay logic is not implemented by this resource pack. Any gameplay extension belongs in a separate Behavior Pack / Script API project.
