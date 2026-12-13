The package is Flutter-only because its API exposes `dart:ui` and Flutter widget types. It has no pure-Dart entrypoint.

Encoded format detection is delegated to the `image` package and Flutter image codecs. The supported input formats therefore depend on those decoders. SVG and `IconData` are not supported conversion inputs.

Several directions are asynchronous because Flutter codec creation and image decoding are asynchronous. Synchronous variants exist only where the matrix lists them.
