# Main Menu Audit

## Verified target source

The exact official Bedrock sample revision for this pack target is available:

- Repository: [Mojang/bedrock-samples](https://github.com/Mojang/bedrock-samples)
- Revision: [`311d63c93481965ccdf29f80d5f5b2fbdde0930d`](https://github.com/Mojang/bedrock-samples/commit/311d63c93481965ccdf29f80d5f5b2fbdde0930d)
- Revision label: `v1.19.50.2`
- Relevant files: `resource_pack/ui/start_screen.json`, `resource_pack/ui/ui_template_buttons.json`, and `resource_pack/ui/_ui_defs.json`

This version-specific source was used to verify that the vanilla shared main-menu text button extends `common_buttons.light_text_button`, and that the Play and Settings buttons retain their own vanilla pressed-button action names.

## Current implementation

The pack's `ui/start_screen.json` now contains two scoped customizations:

1. A shared `start.main_button` style override using the verified vanilla `common_buttons.light_text_button` template. It changes text and border colors to the Premium Gold palette while leaving the native button action definitions intact.
2. The existing background image injection into `start_screen_content.controls`.

Background details:

- Injected control: `elon_menu_bg_a`
- Texture reference: `textures/ui/elon_menu_bg`
- Size: `110% × 108%`
- Anchoring: centered
- Layer: `-10`

The referenced image exists at `textures/ui/elon_menu_bg.png`.

## Current visual behavior intended

- Default text: warm off-white (`#F3F0E8`)
- Hover text: pale gold (`#F0D58B`)
- Pressed text: pale gold (`#F0D58B`)
- Disabled text: muted gray (`#69717D`)
- Default border: graphite (`#343B46`)
- Hover border: metallic gold (`#D6B15E`)
- Pressed border: pale gold (`#F0D58B`)

The design intentionally keeps gold as a state accent rather than outlining every idle control in gold.

## Compatibility and test status

- Exact 1.19.50.2 vanilla control inheritance inspected.
- The custom override uses the existing registered `start_screen.json` UI file.
- The original background injection is retained.
- JSON syntax validation: pending after this implementation commit.
- Visual rendering, controller focus, mouse/touch interaction, localization fit, and Bedrock 1.19.50 in-game behavior: pending.

A valid JSON file and a matching vanilla source revision do not replace runtime testing. If the game ignores the shared template override or displays unexpected states, revert this isolated button-style change before altering vanilla control structure.
