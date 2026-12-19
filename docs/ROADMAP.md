# Elon City Ultimate Roadmap

- Target: Minecraft Bedrock **1.19.50**
- Approved identity: **Premium Gold**
- Scope: **Complete / Ultimate resource-pack overhaul**
- Active branch: `feature/modern-complete-foundation`
- Rule: keep `main` untouched; land work on the feature branch only.

## Phase 0 — Project foundation

- [x] Establish the feature branch and preserve main.
- [x] Record Premium Gold design tokens and implementation principles.
- [x] Audit the existing UI asset inventory and duplicate file groups.
- [x] Verify the 1.19.50.2 vanilla main-menu control inheritance.
- [x] Apply the first main-menu button-state style override.
- [x] Validate the start-screen JSON syntax.
- [ ] Validate the pack in a live Bedrock 1.19.50 client.

## Approved Ultimate scope

The approved scope includes: complete Main Menu and Pause Menu visual redesign; Inventory, Crafting, and all supported containers; full HUD and supported crosshair variants; block and item texture overhaul; custom ore, tool, and weapon visuals; fonts and icons; supported animations and visual effects; custom sounds; supported loading and achievement presentation assets; Persian and English localization; mobile and desktop optimization; and supported Resource Pack settings.

The capability boundary is documented in [RESOURCE_PACK_BOUNDARIES.md](RESOURCE_PACK_BOUNDARIES.md). Features requiring gameplay logic, persistence, tracking, or scripting are tracked as a separate companion Behavior Pack / Script API project.

## Phase 1 — Main menu and navigation

- [x] Retain the existing custom menu background.
- [x] Apply the first Premium Gold button text and border states.
- [ ] Complete the main-menu composition while retaining vanilla actions.
- [x] Audit the vanilla pause button template against the exact 1.19.50.2 sample.
- [x] Add a Premium Gold override for pause-menu button visual states while preserving vanilla actions and focus navigation.
- [ ] Complete pause-screen panel/background composition after runtime validation.
- [ ] Review title, panorama, splash text, and loading-related assets.
- [ ] Check mouse, touch, controller focus, and aspect ratios.

## Phase 2 — Inventory, crafting, and containers

- [x] Audit vanilla 1.19.50 inventory and container UI definitions.
- [x] Establish the first gold slot and selection visual language using existing pack textures.
- [ ] Style inventory, crafting, furnace, chest, anvil, enchanting, and other supported containers.
- [ ] Preserve native item movement, recipe, and container behavior.
- [ ] Test dense inventories and long localized labels.

## Phase 3 — HUD and crosshair

- [ ] Audit HUD control definitions and all existing HUD textures.
- [ ] Establish health, hunger, armor, experience, hotbar, and selected-slot styling.
- [ ] Review crosshair customization only where exposed by the target UI/resource-pack schema.
- [ ] Preserve gameplay information, visibility, and accessibility.
- [ ] Check mobile and desktop aspect ratios and GUI scales.

## Phase 4 — Blocks, items, ores, tools, and weapons

- [ ] Audit the vanilla texture coverage and pack naming conventions.
- [ ] Define a coherent texture resolution and pixel-art/detail policy.
- [ ] Build a representative block and ore texture set first.
- [ ] Build item, tool, and weapon texture sets in controlled batches.
- [ ] Verify atlas references, animation metadata, and item geometry assumptions.
- [ ] Check readability and consistency in first-person and inventory views.

## Phase 5 — Fonts, icons, animation, and visual effects

- [ ] Verify font replacement and glyph coverage against Bedrock 1.19.50.
- [ ] Build a consistent icon family for supported UI elements.
- [ ] Audit supported flipbook texture animation formats and limits.
- [ ] Add supported particle/effect assets only where the resource-pack schema permits.
- [ ] Check memory use and avoid excessive full-screen effects.

## Phase 6 — Audio experience

- [ ] Audit supported sound replacement paths and definitions.
- [ ] Create a restrained UI sound set for supported events.
- [ ] Confirm licensing/ownership of every included audio asset.
- [ ] Test volume balance and avoid replacing unrelated gameplay sounds.

## Phase 7 — Localization and pack settings

- [x] Register English and Persian language identifiers.
- [x] Add initial English and Persian Elon City labels.
- [ ] Expand both locales alongside implemented UI features.
- [ ] Verify glyph coverage, text clipping, and RTL behavior in 1.19.50.
- [ ] Add only pack settings that Bedrock 1.19.50 actually supports.
- [ ] Separate visual preferences from gameplay settings that require scripts.

## Phase 8 — Mobile / desktop optimization

- [ ] Test multiple resolutions, aspect ratios, and GUI scales.
- [ ] Check touch target size and controller focus paths.
- [ ] Optimize texture dimensions, file sizes, alpha channels, and atlases.
- [ ] Review loading time and memory use on lower-end devices.
- [ ] Verify pack priority and compatibility with other common packs.

## Phase 9 — QA and release

- [ ] Parse every JSON file and validate every referenced asset path.
- [ ] Validate language registration and all locale keys.
- [ ] Run Bedrock 1.19.50 desktop and mobile checks where available.
- [ ] Record known limitations and compatibility notes.
- [ ] Package a versioned release only after runtime verification.

## Separate companion project — Behavior Pack / Script API

The following are not promised by a resource pack alone. If required, implement them in a separate companion pack with an API version verified for Bedrock 1.19.50:

- New inventory logic, custom item storage, drag/drop rules, or persistence.
- New crafting mechanics, recipes, and gameplay systems beyond supported data definitions.
- Interactive settings screens that persist custom preferences.
- Achievement tracking, unlock conditions, player statistics, and reward logic.
- Custom gameplay HUD data not exposed by vanilla UI bindings.
- New weapons/tools with custom behavior, abilities, or combat logic.
- Custom menus that require arbitrary scripting or network/server integration.

## Completion standard

A phase is complete only when its assets and definitions are committed, references validate, localization is reviewed, and the result is tested in the target Bedrock version. A roadmap checkbox is not a substitute for an in-game test.
