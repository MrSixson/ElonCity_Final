# Resource Pack Capability Boundaries

Target: Minecraft Bedrock 1.19.50 (vanilla sample baseline 1.19.50.2)

This project is a Resource Pack. It changes supported presentation assets and UI definitions; it does not become a gameplay mod merely because the roadmap is ambitious.

## Supported in the Resource Pack

- Replace supported block, item, entity, and UI textures.
- Override supported UI JSON definitions while preserving vanilla bindings and button actions.
- Register language files and translate exposed text keys.
- Replace supported fonts and glyph assets, subject to Bedrock format and glyph coverage.
- Replace supported sound assets and definitions.
- Use supported flipbook/animated texture metadata and resource-pack visual assets.
- Tune supported UI layout and visual states for desktop, touch, and controller layouts.
- Add pack metadata and supported pack-level settings.

Every feature must be checked against the exact 1.19.50 schema. A filename existing in the pack does not prove that the engine reads it.

## Requires a companion Behavior Pack / Script API

- New gameplay mechanics, custom weapon abilities, and tool behavior.
- Custom inventory data, persistence, drag/drop rules, and new inventory logic.
- Scripted crafting workflows or recipe behavior beyond supported recipe data.
- Achievement progress tracking, unlock conditions, rewards, and custom statistics.
- HUD values that are not exposed through vanilla UI bindings.
- Interactive settings with custom persisted values.
- Server, database, account, permission, or network integration.
- Arbitrary custom menus that need scripting, state, or navigation beyond supported UI bindings.

For Bedrock 1.19.50, the companion project's Script API module versions and manifest dependencies must be verified against that exact client/server release before implementation. Do not copy current stable API versions into a 1.19.50 pack blindly.

## Special cases requiring proof

- Loading screens: only supported loading-related assets or exposed screens can be replaced; no guarantee of a fully custom loading flow.
- Achievements: supported vanilla presentation assets may be restyled, but the pack cannot create or track new achievements by itself.
- Crosshairs: only exposed texture/UI routes are customizable; arbitrary runtime crosshair switching may require scripting or may not be exposed.
- Animations and effects: use only Bedrock-supported flipbook, particle, and animation asset formats. UI animation is not equivalent to adding arbitrary game logic.

## Compatibility rule

Keep the native control tree, bindings, button IDs, focus navigation, and accessibility behavior unless the target-version source proves a safe override. Test on Bedrock 1.19.50 before marking any runtime feature complete.
