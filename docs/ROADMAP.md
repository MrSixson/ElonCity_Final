# Elon City Complete Edition Roadmap

- Target: Minecraft Bedrock **1.19.50**
- Approved identity: **Premium Gold**
- Approved scope: **Complete resource-pack visual overhaul**
- Active branch: `feature/modern-complete-foundation`

## Phase 0 — Safe project foundation

- [x] Preserve `main` and work on a dedicated feature branch.
- [x] Document the resource-pack scope and target engine version.
- [x] Add English and Persian language registration and starter labels.
- [x] Record the approved Premium Gold visual direction.
- [ ] Validate the pack in Bedrock 1.19.50.

## Phase 1 — Design system and main menu

- [x] Define palette, typography principles, spacing, and component states.
- [x] Audit the current start-screen override and its limitations.
- [x] Verify the exact vanilla 1.19.50.2 start-screen control tree and action bindings.
- [x] Apply the first Premium Gold button-state styling override while retaining vanilla action definitions.
- [ ] Check common desktop and mobile aspect ratios and GUI scales.

## Phase 2 — Core interface

- [ ] Inventory and crafting panel consistency.
- [ ] Normal, hover, pressed, disabled, and focused button states where supported.
- [ ] Dialog backgrounds and nine-slice behavior.
- [ ] Hotbar and selected-slot clarity.
- [ ] Container and tooltip readability.

## Phase 3 — Gameplay HUD

- [ ] Health, hunger, armor, and experience visual consistency.
- [ ] Hotbar, selection, and status indicators.
- [ ] Readability at different GUI scales and screen ratios.
- [ ] Preserve all vanilla gameplay information and behavior.

## Phase 4 — World and item visual overhaul

- [ ] Audit existing block and item coverage before replacing assets.
- [ ] Establish a coherent texture style and resolution policy.
- [ ] Update selected high-visibility assets in controlled batches.
- [ ] Review particles and sound replacements only where supported and appropriate.

## Phase 5 — Polish and compatibility

- [ ] Audit texture dimensions, alpha channels, file sizes, and duplicate assets.
- [ ] Check every texture reference in UI JSON.
- [ ] Validate JSON and localization files.
- [ ] Test on Bedrock 1.19.50 and record known limitations.
- [ ] Package a versioned release only after in-game verification.

## Separate gameplay extension

Custom gameplay mechanics, server systems, and scripted interactions must live in a separate Behavior Pack / Script API project with an explicitly verified 1.19.50-compatible API target. They are outside this resource pack's scope.
