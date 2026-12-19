# Main Menu Audit

## Current implementation

The current `ui/start_screen.json` uses the Bedrock UI modification pattern:

- Namespace: `start`
- Target control collection: `start_screen_content.controls`
- Operation: `insert_front`
- Injected control: `elon_menu_bg_a`
- Texture reference: `textures/ui/elon_menu_bg`
- Size: `110% × 108%`
- Anchoring: centered
- Layer: `-10`

The referenced image exists at `textures/ui/elon_menu_bg.png`.

## What is currently present

The current start-screen override adds a background image only. It does not define a custom navigation layout, branded button states, a side information panel, or additional menu sections.

## Redesign direction

The approved visual direction is Modern Dark. The redesign should preserve Minecraft's native navigation actions and focus behavior while introducing a restrained dark visual system:

1. Keep the existing background asset as the visual foundation until a replacement is explicitly approved.
2. Build the menu around clear hierarchy and readable spacing.
3. Restyle supported button visuals without removing or renaming vanilla action bindings.
4. Keep text localization compatible with both `en_US` and `fa_IR`.
5. Avoid unsupported controls, scripting assumptions, or UI properties that have not been verified against Bedrock 1.19.50.

## Compatibility gate

This repository targets Minecraft Bedrock 1.19.50. UI JSON must be checked against the exact vanilla UI definitions for that version. A syntactically valid JSON file is not proof that the game accepts its control schema.

No gameplay behavior is implemented by this resource pack. Any gameplay logic belongs in a separate Behavior Pack / Script API project.

## Next implementation checks

- Inspect the vanilla 1.19.50 start-screen control tree and action bindings.
- Confirm the exact supported properties and inheritance patterns for injected controls.
- Implement the visual layer in small, reversible commits.
- Validate the pack in Minecraft Bedrock 1.19.50 before calling the menu complete.
