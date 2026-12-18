Port a small geometry, color, or locale utility that currently imports `dart:ui` to run as a pure Dart command-line program with `pure_dart_ui`.

Replace the `dart:ui` import, keep the same `Rect`, `Offset`, `Color`, or `Locale` logic working, and run the program.

Inspect the installed package version and public API before changing code. Preserve existing behavior, handle relevant failures and resource ownership, and make any required project changes. Keep the implementation self-contained, add or update a minimal working example and relevant tests, then run static analysis and tests. Report the package version, changed files, and verification results.
