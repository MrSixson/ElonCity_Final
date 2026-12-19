# Elon City

**Elon City** is a Minecraft Bedrock resource pack targeting **Bedrock 1.19.50**. The project customizes supported UI definitions, interface textures, and localization.

## Approved visual direction

The Complete Edition follows a **Premium Gold** identity:

- Near-black and deep graphite foundations
- Restrained metallic-gold accents for focus and selection
- Cinematic, uncluttered composition
- Consistent button, panel, slot, and dialog states
- Strong text contrast and readable spacing
- Minecraft-native interaction behavior wherever possible

The approved scope is a full resource-pack visual overhaul: main menu, core UI, HUD assets, supported block/item textures, localization, and final compatibility checks.

## Compatibility and scope

- Target / minimum engine version: `1.19.50`
- Pack format: `2`
- Module type: `resources`

This repository is a **resource pack**, not the Minecraft game engine. It can replace supported assets, UI definitions, and language strings. It cannot independently add gameplay mechanics, server logic, custom inventory behavior, or arbitrary scripted interactions. Those require a separate compatible Behavior Pack / Script API project.

## Repository layout

- `manifest.json` — pack metadata and engine compatibility
- `ui/` — Bedrock UI JSON definitions
- `textures/ui/` — interface textures
- `texts/` — language registry and translations
- `docs/` — design system, audits, and implementation roadmap

## Development principles

1. Preserve `main`; all work stays on feature branches until reviewed.
2. Keep UI JSON changes scoped, reversible, and grounded in the 1.19.50 schema.
3. Preserve vanilla actions, focus navigation, controller support, and accessibility.
4. Validate JSON syntax and resource references before in-game testing.
5. Check texture dimensions, alpha, scaling, and memory impact.
6. Do not mark a feature complete until it has been tested in Bedrock 1.19.50.

See the [design system](docs/DESIGN_SYSTEM.md), [asset audit](docs/ASSET_AUDIT.md), [roadmap](docs/ROADMAP.md), [main-menu audit](docs/MAIN_MENU_AUDIT.md), and [capability boundaries](docs/CAPABILITY_BOUNDARIES.md).
