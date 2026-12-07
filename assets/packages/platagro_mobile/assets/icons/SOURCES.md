# Icon sources

## Mobile UI Kit

The [PlatAgro Mobile UI Kit Icons section](https://www.figma.com/design/sOt4IMsUsRq8LofOBdPLrA/PlatAgro-%E2%80%94-Mob-UI-Kit?node-id=6-37) contains 45 icon components. Each base SVG comes from its individual Figma component. Nineteen were downloaded through Figma MCP and stripped of the enclosing section background. All nineteen match the artwork in the local Figma exports supplied by the project owner. The remaining 26 were copied from those exports.

The exports contain Lucide-style artwork. The Figma section metadata does not identify the upstream version or declare a license. The [Lucide and Feather notices](LICENSE-LUCIDE-FEATHER.txt) are retained alongside the catalog.

## Existing icons retained

The migration retains five existing glyphs absent from the UI Kit:

- `ellipsis` and `house` come from [Lucide 0.487.0](https://github.com/lucide-icons/lucide/tree/0.487.0/icons). [Lucide and Feather notices](LICENSE-LUCIDE-FEATHER.txt)
- `x-circle` comes from the existing PlatAgro web sprite at revision `29347c067ae9ab64860bc060da3dae8583cefb6a`, path `src/app/shared/ui/icon/icons.svg`. [Retained icon notices](LICENSE-LUCIDE-FEATHER.txt)
- `calendar-today-outlined` and `route-outlined` were exported from Flutter SDK 3.47.9's MaterialIcons-Regular.otf using the glyph mappings in material_ui 1.1.1. The export converts glyph outlines to a 24 × 24 SVG viewport. Font SHA-256: `d9865b671a09d683d13a863089d8825e0f61a37696ce5d7d448bc8023aa62453`. [License supplied with the font](LICENSE-MATERIAL-ICONS.txt)

The `-active.svg` files use the corresponding base icon geometry with the stroke width changed from 2 to 2.4.
