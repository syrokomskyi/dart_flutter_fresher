## Capability map

The package combines `uni_color_model` typed colors with the curated tables from `uni_color_palette`. It is a lookup and nearest-match layer, not a new palette data source.

| Member | Kind | Description |
| --- | --- | --- |
| `UniColorName` | class | Palette-scoped lookup service for value-by-name, exact name-by-value, and nearest-color queries. |
| `value` | method | Returns the color associated with a palette name, or `null` when absent. |
| `name` | method | Returns the exact palette name for a color with matching model and channels, or `null` when absent. |
| `closest` | method | Returns the palette color with the smallest distance under a caller-selected `ColorDistance`. |
| `ColorDistance` | abstract class | Distance contract between numeric colors. |
| `RgbColorSqrtDistance` | class | Euclidean distance over RGB numeric channels. |
| `RgbColorSquareDistance` | class | Squared channel distance; useful when only ordering is needed. |
| `zeplinPalette` and other palette constants | re-exported data | Built-in palettes supplied by `uni_color_palette`. |
| `RgbInt8Color` / `UniColor` | re-exported classes | Typed color values supplied by `uni_color_model`. |

The public API does not provide a global color-name registry independent of a palette.
