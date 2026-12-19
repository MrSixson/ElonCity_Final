# Elon City Complete Edition Roadmap

Target: Minecraft Bedrock **1.19.50**  
Visual direction: **Modern Dark**  
Current delivery: foundation and localization

## Phase 0 — Safe project foundation

- [x] Preserve `main` and work on a dedicated feature branch.
- [x] Document the actual project type and engine target.
- [x] Add an explicit language registry and Persian translation starter.
- [ ] Validate the pack in Bedrock 1.19.50.

## Phase 1 — Main menu

- Review the existing `ui/start_screen.json` modification against the 1.19.50 UI schema.
- Rework the menu composition around spacing, contrast, and a restrained accent.
- Check scaling at common desktop and mobile aspect ratios.
- Verify that vanilla controls remain reachable and functional.

## Phase 2 — Core interface

- Inventory and crafting panel consistency.
- Button normal / hover / pressed states.
- Dialog backgrounds and nine-slice behavior.
- Hotbar and selected-slot clarity.

## Phase 3 — Gameplay HUD

- Health, hunger, armor, and experience bar visual consistency.
- Readability at different GUI scales.
- Avoid hiding vanilla information or changing gameplay behavior through a resource pack.

## Phase 4 — Polish and compatibility

- Audit texture dimensions, alpha channels, and duplicate assets.
- Check every texture reference in UI JSON.
- Validate JSON and localization files.
- Test on Bedrock 1.19.50 and record known limitations.
- Package a versioned release only after in-game verification.

## Separate gameplay extension (future)

If the project later needs custom gameplay mechanics, create a separate Behavior Pack / Script API repository with an explicit 1.19.50-compatible API target. Do not mix scripts or behavior manifests into this resource pack.
