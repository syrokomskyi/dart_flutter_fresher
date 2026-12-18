The package is pure Dart and runs wherever the Dart SDK runs, including web and WebAssembly targets. Only `UniPalette.file` is platform-specific because file-system access requires `dart:io`; in-memory palette construction remains platform-neutral.

RGB is the conversion hub. RGB/ARGB colors convert to HSL, HSV, CMYK, and CIE XYZ; those models convert back to normalized double RGB or int8 RGB and can chain through RGB to one another. Alpha is outside those four color models and is discarded when converting from ARGB.

HSL and HSV use hue in degrees, normalized saturation, and normalized lightness/value. CMYK uses normalized fractions scaled to 8-bit integer channels, so CMYK round trips are limited to 8-bit precision. XYZ uses the standard sRGB/D65 matrix; converting out-of-gamut XYZ values to RGB clips channels to the displayable `[0, 1]` range.

`RgbDoubleColor` and `ArgbDoubleColor` interpret channels as normalized `[0, 1]` values. Their int8 conversion members scale channels and clip out-of-range values. Hex conversion validates channel count and range for the supported int8 forms. RGB-to-ARGB conversion explicitly adds opaque alpha; ARGB-to-RGB conversion discards alpha.

`UniColor` equality is structural. It includes channel metadata, names, indexes, codes, and grouping, not only the numeric channel values. Use targeted channel comparisons when metadata should be ignored.

`UniPalette.file` currently supports RGB/ARGB int8 JSON rows only. Palette data validation is deliberate: invalid row lengths and out-of-range channels throw `FormatException`.
