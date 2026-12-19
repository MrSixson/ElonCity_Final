# Resource Pack Capability Boundaries

Target: Minecraft Bedrock 1.19.50.

This project must distinguish visual customization from gameplay implementation. The resource pack owns assets and supported client presentation. A companion Behavior Pack / Script API project is required for features that introduce state, rules, persistence, or new gameplay logic.

## Resource Pack scope

The resource pack can provide, subject to the 1.19.50 schema:

- Replacement UI textures and supported UI JSON modifications.
- Main menu, pause menu, inventory, crafting, container, HUD, and tooltip visual changes where those screens expose supported controls.
- Block and item texture replacements using supported atlases and identifiers.
- Supported font, glyph, localization, sound, and flipbook texture assets.
- Supported particle and visual assets where the resource-pack format exposes them.
- Pack metadata, language registration, and visual presentation.

## Requires a companion Behavior Pack / Script API

These must not be represented as resource-pack-only features:

- New inventory mechanics, custom storage, persistence, or arbitrary drag/drop behavior.
- Custom crafting logic, new gameplay rules, and server-side validation.
- Achievement tracking, unlock conditions, player statistics, or reward grants.
- Persistent user settings or arbitrary settings pages.
- New weapon/tool abilities, combat logic, or custom interactions.
- HUD elements that display custom dynamic data unavailable through vanilla UI bindings.
- Network integration, server communication, or account-linked functionality.

Some content features such as adding items, recipes, or entities may be supported through Behavior Pack data definitions without scripts; advanced behavior may need Script API. Verify the exact 1.19.50 feature and API availability before implementation.

## Compatibility rules

1. Do not copy UI JSON from newer Bedrock releases without auditing it against 1.19.50.
2. Keep vanilla action bindings and navigation unless a supported replacement is verified.
3. Validate JSON, identifiers, atlas paths, animation metadata, and language keys.
4. Test desktop and mobile layouts independently.
5. Keep the resource pack installable and useful without the companion pack.
6. Label any untested feature as pending, not complete.
