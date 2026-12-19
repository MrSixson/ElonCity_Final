# Premium Gold Design System

This document is the visual source of truth for the Elon City Complete Edition. It defines design intent, not unsupported Bedrock UI properties.

## Identity

- Product: Elon City
- Direction: Premium Gold
- Mood: cinematic, refined, modern, calm
- Principle: dark surfaces carry the interface; gold is a deliberate accent, never a wall-to-wall fill.

## Color tokens

| Token | Hex | Intended use |
|---|---|---|
| `color.canvas` | `#080A0E` | Main background and deepest surfaces |
| `color.surface` | `#11151C` | Cards, panels, inventory surfaces |
| `color.surface.raised` | `#1A2029` | Raised panels and hover backgrounds |
| `color.border` | `#343B46` | Subtle separators and panel edges |
| `color.gold` | `#D6B15E` | Primary accent, selected state, key highlights |
| `color.gold.light` | `#F0D58B` | Bright highlight and active emphasis |
| `color.gold.deep` | `#8C6A2D` | Pressed/low-light accent details |
| `color.text.primary` | `#F3F0E8` | Main readable text |
| `color.text.secondary` | `#A7ADB7` | Supporting labels |
| `color.text.disabled` | `#69717D` | Disabled labels only |
| `color.status.success` | `#75B88A` | Success feedback |
| `color.status.warning` | `#D9A441` | Warning feedback |
| `color.status.danger` | `#D16B68` | Error/destructive feedback |

### Contrast rules

- Primary text must remain readable against every dark surface.
- Gold must not be used for long paragraphs or tiny low-contrast labels.
- Never communicate selection or status through color alone; retain shape, icon, or focus cues where supported.
- Avoid pure black/white extremes when a softer token provides equal clarity.

## Typography

- Prefer the native Minecraft font where replacing it would reduce legibility or compatibility.
- Use concise labels and clear hierarchy.
- Keep menu labels short; do not compress text to force a decorative layout.
- Persian and English strings must both fit without clipping.
- Do not assume a custom font or right-to-left layout feature exists unless verified in Bedrock 1.19.50.

## Component states

| Component | Default | Hover / focus | Pressed / selected | Disabled |
|---|---|---|---|---|
| Primary button | Graphite surface, gold edge/detail | Brighter gold focus cue | Deep gold detail, clear pressed feedback | Muted surface and text |
| Secondary button | Dark surface, quiet border | Raised graphite | Darker pressed surface | Muted border and text |
| Panel | Near-black surface | N/A | N/A | N/A |
| Inventory slot | Dark inset cell | Gold focus outline if supported | Gold selection frame | Keep slot readable |
| Dialog | Raised graphite | N/A | Clear primary action | Disabled action remains legible |

State names are design requirements. They must be mapped only to actual supported controls and states in the target UI schema.

## Layout and spacing

- Favor generous outer margins and consistent alignment.
- Group related controls; avoid decorative panels that compete with the play action.
- Keep the primary action visually dominant.
- Maintain safe areas around screen edges.
- Check wide, standard, and tall aspect ratios plus multiple GUI scales.

## Texture direction

- Use subtle material depth rather than noisy gradients.
- Keep metallic highlights restrained and consistent in direction.
- Use crisp edges at native UI scale; avoid excessive blur, glow, or tiny ornament.
- Preserve transparent padding and expected texture bounds for UI sprites.
- Optimize large backgrounds and panorama images; inspect file size and alpha before release.

## Main menu composition

Intended hierarchy:

1. Elon City identity / title
2. Primary Play action
3. Secondary navigation such as Settings and other vanilla destinations, only where the base screen exposes them
4. Optional compact supporting information
5. Existing background artwork as the scene foundation

Do not invent navigation actions. Preserve the vanilla action bindings and focus sequence from the exact 1.19.50 source.

## Compatibility and acceptance

A design change is ready for implementation only when:

- The relevant 1.19.50 vanilla control structure is known.
- Every referenced texture exists with the expected path and case.
- JSON parses successfully.
- English and Persian labels fit.
- Mouse, touch, and controller navigation remain usable where supported.
- The result has been tested in the target game version.

A design document or valid JSON file alone does not count as in-game verification.
