## Capability map

The package separates a typed color value from its serialized representations. Conversions are extension methods rather than a hidden global registry.

| Member | Kind | Description |
| --- | --- | --- |
| `UniColor<T>` | class | Structural color value with model, channels, channel depths, index, code, localized names, and palette grouping metadata. |
| `NumColor<T>` / `Int8Color` | classes | Numeric color specializations; `Int8Color` fixes five channels to 8-bit ranges. |
| `ArgbInt8Color` / `RgbInt8Color` | classes | Concrete typed RGB colors with optional alpha in the ARGB form. |
| `ArgbDoubleColor` / `RgbDoubleColor` | classes | Normalized double-channel RGB forms. |
| `CmykInt8Color` | class | Concrete CMYK color whose normalized cyan, magenta, yellow, and black fractions are scaled to 8-bit channels. |
| `HslDoubleColor` / `HsvDoubleColor` | classes | Hue-saturation-lightness and hue-saturation-value colors with hue in degrees and normalized non-hue channels. |
| `XyzDoubleColor` | class | CIE XYZ color using the sRGB/D65 white-normalized scale. |
| `ColorModel` | enum | Model labels for RGB, CMYK, HSL, HSV, XYZ, and unspecified values. |
| `ColorChannelPresentation` | enum | Controls whether integer channel serialization is hex-oriented or decimal-oriented where supported. |
| `rgbInt8*` / `argbInt8*` extensions | conversion members | Convert RGB/ARGB int8 colors across typed objects, integers, hex strings, and channel lists. |
| `hslDoubleColor` / `hsvDoubleColor` / `cmykInt8Color` / `xyzDoubleColor` | conversion members | Convert RGB colors into the supported color spaces; inverse conversions return normalized double or int8 RGB and can chain through RGB to other spaces. |
| `hex` and string normalization extensions | helpers | Normalize and serialize supported hex channel representations. |
| `Names` | class | Localized color-name map used by palette entries. |
| `UniPalette<T>` | class | A named/list-based color palette with lookup, count, source, license, iterable construction, and JSON-list file loading for RGB int8 data. |

Generated API documentation is the exact member inventory; this map defines the intended use surface.
