# Phase 3 — HUD visual foundation

Target baseline: Bedrock 1.19.50.2 vanilla UI sample.

Implemented:
- Reuse the existing gold experience-bar textures for the vanilla XP bar.
- Apply a gold level-label color.
- Explicitly bind the selected hotbar image to the pack's gold selected-slot texture.
- Preserve vanilla HUD renderers, data bindings, hotbar collections, and input mappings.

Scope boundary:
- This is a visual override only. It does not create new HUD statistics or arbitrary runtime crosshair switching. Those require exposed vanilla bindings or a companion script.

Validation:
- [x] Override JSON parses as strict JSON.
- [ ] Runtime test on desktop and touch/mobile layouts.
- [ ] Check safe-area behavior, HUD scaling, and visibility in survival/creative.
- [ ] Verify crosshair texture override routes against Bedrock 1.19.50 before implementing them.
