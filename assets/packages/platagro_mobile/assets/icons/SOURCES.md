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

## Buyer Dashboard

The Buyer Dashboard in Figma Make imports `MessageSquare`, `PackageCheck`, and `Gavel` from `lucide-react` 0.487.0. `message-square.svg` and `gavel.svg` come from the matching [Lucide 0.487.0 release](https://github.com/lucide-icons/lucide/tree/0.487.0/icons). The dashboard uses the existing Mobile UI Kit export for `package-check.svg`. [Lucide and Feather notices](LICENSE-LUCIDE-FEATHER.txt)

The Producer Dashboard in Figma Make imports `FileCheck`, `Store`, and `MessagesSquare` from `lucide-react`. The corresponding SVGs come from [Lucide 0.487.0](https://github.com/lucide-icons/lucide/tree/0.487.0/icons). [Lucide and Feather notices](LICENSE-LUCIDE-FEATHER.txt)

The Producer Products sort-and-filter control uses `SlidersHorizontal` from the same [Lucide release](https://github.com/lucide-icons/lucide/blob/0.487.0/icons/sliders-horizontal.svg). [Lucide and Feather notices](LICENSE-LUCIDE-FEATHER.txt)

The Producer Products action sheet uses `Edit3`, an alias of `PenLine` in the Figma Make prototype. `pen-line.svg` uses the geometry from [Lucide React 0.487.0](https://cdn.jsdelivr.net/npm/lucide-react@0.487.0/dist/esm/icons/pen-line.js). [Lucide and Feather notices](LICENSE-LUCIDE-FEATHER.txt)

File Input uses the existing UI Kit `upload.svg` and `file-text.svg` exports. The `circle-alert.svg` and `trash-2.svg` paths come from [Lucide React 0.487.0](https://registry.npmjs.org/lucide-react/-/lucide-react-0.487.0.tgz). [Lucide and Feather notices](LICENSE-LUCIDE-FEATHER.txt)

## Buyer Requests

The Buyer Requests Figma Make page imports `Filter` from `lucide-react` 0.487.0, where it is an alias of `Funnel`. `filter.svg` uses the original path from `package/dist/esm/icons/funnel.js` in the [published Lucide React package](https://registry.npmjs.org/lucide-react/-/lucide-react-0.487.0.tgz). [Lucide and Feather notices](LICENSE-LUCIDE-FEATHER.txt)

The Buyer Requests page and its New Request flow use `Plus`, `Download`, and `ClipboardCheck` from the same release. Their repository SVGs use the geometry from `package/dist/esm/icons/plus.js`, `download.js`, and `clipboard-check.js`.

## Buyer Marketplace

The favorites controls use [Heart from Lucide 0.487.0](https://github.com/lucide-icons/lucide/blob/0.487.0/icons/heart.svg). [Lucide and Feather notices](LICENSE-LUCIDE-FEATHER.txt)
