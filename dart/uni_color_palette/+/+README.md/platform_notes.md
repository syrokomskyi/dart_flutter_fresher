The package is pure Dart and offline: all built-in palette data ships with the package.

Built-in palettes are RGB int8 data. They do not provide CMYK, HSL, perceptual distance, or color-space conversion behavior.

Most palette names are unique, but the legacy RAL table contains documented duplicate names across distinct colors. Lookup by such a name can only return the first entry; use positional iteration or RGB values when the distinction matters.

PANTONE® trademarks belong to Pantone LLC, and RAL® trademarks belong to the respective RAL entities. The package records source and license metadata, but the consumer remains responsible for deciding whether a particular redistribution or product use is permitted.

Large embedded tables increase package size and compilation input. Import this package only when the palette data itself is required.
