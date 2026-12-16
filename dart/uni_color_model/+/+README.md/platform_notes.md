The package is pure Dart and runs wherever the Dart SDK runs, including web and WebAssembly targets. Only `UniPalette.file` is platform-specific because file-system access requires `dart:io`; in-memory palette construction remains platform-neutral.

Only RGB/ARGB conversion paths are implemented in practice. CMYK, HSL, HSV, and XYZ appear in the `ColorModel` vocabulary but do not have general conversion implementations.

Hex conversion validates channel count and range for the supported int8 forms. RGB-to-ARGB conversion explicitly adds opaque alpha; ARGB-to-RGB conversion discards alpha.

`UniColor` equality is structural. It includes channel metadata, names, indexes, codes, and grouping, not only the numeric channel values. Use targeted channel comparisons when metadata should be ignored.

`UniPalette.file` currently supports RGB/ARGB int8 JSON rows only. Palette data validation is deliberate: invalid row lengths and out-of-range channels throw `FormatException`.
