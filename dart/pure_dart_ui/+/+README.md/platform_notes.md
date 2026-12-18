The package is pure Dart and runs everywhere the Dart SDK runs — VM, web, and compiled targets.

This is a deliberate subset: only the classes listed in the capability map exist. Code that touches painting, text layout, or image codecs in `dart:ui` still needs Flutter.

The adaptation tracks the Flutter engine sources, where `Color` components are floating-point values; code compiled against the legacy integer-only assumptions may behave differently in edge rounding cases. `Locale` mirrors Flutter's subtag canonicalization but does not validate every CLDR subtag at construction time, matching `dart:ui`. The types are structurally similar to `dart:ui`'s but are not the same types — values do not pass across the Flutter boundary without conversion.
