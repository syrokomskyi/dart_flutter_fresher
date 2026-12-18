## Capability map

The package mirrors a slice of `dart:ui` with the same API shape, adapted from the Flutter sources for the pure Dart VM.

| Member | Kind | Description |
| --- | --- | --- |
| `Color` | class | Immutable color with floating-point components, the modern `withValues` API, legacy integer constructors, and `ColorSpace` support. |
| `ColorSpace` | enum | `sRGB`, `extendedSRGB`, and `displayP3`. |
| `OffsetBase` | abstract class | Common base for `Offset` and `Size` with comparison operators. |
| `Offset` | class | 2D vector with distance, direction, scaling, and translation operators. |
| `Size` | class | Width-height pair with aspect ratio and containment helpers. |
| `Rect` | class | Immutable rectangle with construction, intersection, and containment geometry. |
| `Locale` | class | Unicode language, script, and region identifier with deprecated-subtag canonicalization and BCP47 output. |
| `lerpDouble` | function | Linear interpolation tolerating null operands. |
| `clampDouble` | function | Clamps a value into a range. |

Anything in `dart:ui` beyond this slice — painting, text layout, image codecs, windowing — is not part of the package.
