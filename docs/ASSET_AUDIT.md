# Existing UI Asset Audit

This audit records the assets currently present on `feature/modern-complete-foundation`. It is an inventory, not a claim that every texture has already been visually inspected or tested in-game.

## Current UI asset groups

| Group | Existing files | Notes |
|---|---|---|
| Main-menu artwork | `elon_menu_bg.png` | Existing 2.56 MB background; retain until a replacement is approved. |
| Panorama | `panorama_0.png` through `panorama_5.png` | Six panorama faces are present. Verify orientation, dimensions, and visual continuity in-game. |
| Buttons | `button_borderless_dark*`, `button_borderless_light*`, `pressed_button_borderless_light.png` | Normal, hover, and pressed variants exist; several named variants currently share identical Git blob hashes. |
| Dialogs | `dialog_background_dark.png`, `dialog_background_opaque.png` and matching JSON descriptors | Dark and opaque names currently point to identical file contents. |
| Inventory / armor | `item_cell.png`, `empty_armor_slot_*.png` | Inventory cell and armor-slot assets are present. |
| Hotbar | `hotbar_0.png` through `hotbar_8.png`, `selected_hotbar_slot.png` | Nine hotbar slot files exist; all nine currently share the same Git blob hash. |
| Status | `heart.png`, `heart_half.png`, `heart_background.png`, experience bar textures | Basic health and experience assets are present. |
| Navigation | `arrow_active.png`, `arrow_inactive.png`, `arrow_large.png` | Arrow assets are present. |
| Branding | `minecraft_title.png`, `title.png` | Title-related textures are present. |

## Confirmed identical-content groups

The following pairs/groups share the same Git blob SHA in the current branch tree, which means their stored file contents are identical:

- `button_borderless_dark.png` and `button_borderless_light.png`
- `button_borderless_darkhover.png` and `button_borderless_lighthover.png`
- `button_borderless_darkpressed.png`, `button_borderless_lightpressed.png`, and `pressed_button_borderless_light.png`
- `dialog_background_dark.json` and `dialog_background_opaque.json`
- `dialog_background_dark.png` and `dialog_background_opaque.png`
- `hotbar_0.png` through `hotbar_8.png`

Identical files are not automatically a bug: vanilla UI may reference separate filenames for different states. Do not delete, rename, or consolidate these files until every reference and the target game's rendering have been checked.

## Implementation priorities

1. Inspect dimensions, alpha channel, and visible artwork of each texture before editing.
2. Keep filenames and expected sprite bounds stable unless all references are updated together.
3. Create distinct button states only after confirming the UI schema actually selects those files.
4. Redesign hotbar and slot visuals as a coherent set; do not assume the nine identical source files are nine independent designs.
5. Check the large menu background and six panorama faces for visual continuity and memory cost.
6. Re-run the reference audit after each asset batch.

## Verification status

- Repository tree and blob identities: inspected.
- JSON syntax for the manifest, language registry, start-screen definition, and dialog descriptor: valid.
- Pixel dimensions, alpha, visual quality, and in-game appearance: not yet verified.
- Minecraft Bedrock 1.19.50 runtime test: pending.
