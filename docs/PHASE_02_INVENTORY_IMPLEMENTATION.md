# Phase 2 — Inventory, crafting, and container visuals

Target baseline: Bedrock 1.19.50.2 vanilla UI sample.

Implemented in this phase:
- Add a focused `crafting` namespace override file.
- Reuse the pack's existing gold-framed `textures/ui/item_cell.png` for the supported inventory/container cell background variants.
- Apply gold title colors to the inventory and crafting labels.
- Reuse the existing selected hotbar gold frame for selected inventory cells.
- Preserve vanilla item collections, slot button prototypes, mappings, recipe logic, and container behavior by overriding only visual properties.

Not included:
- New inventory data model, persistence, drag/drop logic, custom item metadata, or new crafting mechanics. Those require a companion Behavior Pack / Script API and version-specific validation.

Validation:
- [x] Override JSON parses as strict JSON.
- [ ] Runtime test on Bedrock 1.19.50, including survival inventory, creative inventory, crafting table, furnace, chest, and mobile touch.
- [ ] Inspect all container types and accessibility/focus navigation.
