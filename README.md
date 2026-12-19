# Elon City

**Elon City** is a Minecraft Bedrock resource pack targeting **Bedrock 1.19.50**. The project currently customizes the start screen, selected interface textures, and a small set of UI labels.

## Project direction

The complete edition is being developed around a **Modern Dark** visual language:

- Graphite and near-black surfaces
- Restrained cool accent colors
- Clear hierarchy and readable typography
- Consistent states for buttons, selected slots, and panels
- Minecraft-native visual language where replacing it would hurt usability

## Compatibility

- Minimum engine version declared by the pack: `1.19.50`
- Pack format: `2`
- Module type: `resources`

This repository is a **resource pack**, not the Minecraft game engine or a full client source tree. Resource packs can change supported assets, UI definitions, and localization. Gameplay logic requires a compatible Behavior Pack / Script API project and must be kept separate.

## Repository layout

- `manifest.json` — pack metadata and engine compatibility
- `ui/` — Bedrock UI JSON definitions
- `textures/ui/` — interface textures
- `texts/` — language list and translations
- `docs/` — development notes and roadmap

## Development principles

1. Preserve the original pack on `main`; develop on feature branches.
2. Keep every UI JSON change scoped and reversible.
3. Validate JSON syntax and resource references before testing in-game.
4. Test on Bedrock 1.19.50 rather than assuming newer UI schemas work.
5. Do not claim a visual or gameplay feature is complete until it has been tested in the target client.

See [the roadmap](docs/ROADMAP.md) for the staged implementation plan.
