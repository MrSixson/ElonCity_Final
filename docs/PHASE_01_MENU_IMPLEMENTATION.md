# Phase 1 — Menu implementation notes

Target baseline: Mojang Bedrock Samples revision `311d63c93481965ccdf29f80d5f5b2fbdde0930d` (Bedrock 1.19.50.2).

## Main menu

- Existing custom background injection remains in `ui/start_screen.json`.
- Existing `start.main_button` override retains the vanilla `common_buttons.light_text_button` inheritance and native button action.
- Premium Gold default, hover, pressed, and locked text/border colors are defined in the override.
- Do not replace vanilla navigation or input mappings merely to change appearance.

## Pause menu

- Vanilla pause screen defines `pause.pause_button_template@common_buttons.light_text_button`.
- The first override is implemented in `ui/pause_screen.json`.
- It preserves the vanilla 28px button sizing, focus identifier, and directional focus properties.
- It changes only supported visual-state color variables: default, hover, pressed, locked, and light border states.
- All buttons continue to inherit their vanilla pressed-button IDs and text keys.

## Validation

- [x] Confirm exact vanilla pause template name and inheritance in the 1.19.50.2 sample.
- [x] Add the pause template visual override.
- [ ] Validate JSON syntax in CI or a local parser.
- [ ] Confirm UI override resolution in a live Bedrock 1.19.50 client.
- [ ] Check keyboard, touch, and controller navigation.
- [ ] Review wide, 16:9, 4:3, and narrow/mobile layouts.

## Reference source

- Vanilla pause UI: https://github.com/Mojang/bedrock-samples/blob/311d63c93481965ccdf29f80d5f5b2fbdde0930d/resource_pack/ui/pause_screen.json
- Vanilla start UI: https://github.com/Mojang/bedrock-samples/blob/311d63c93481965ccdf29f80d5f5b2fbdde0930d/resource_pack/ui/start_screen.json
