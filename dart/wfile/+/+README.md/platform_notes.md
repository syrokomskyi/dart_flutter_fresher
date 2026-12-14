The package depends on `dart:io` and runs on the Dart VM — command-line and server. It does not compile for the browser.

All operations are synchronous. Image decoding is delegated to the `image` package, so the supported formats are the ones that package decodes.

MIME detection is extension-first: an unknown or misleading extension falls through to a simple printable-character heuristic, which can misclassify formats it does not know. An empty string from `mime` means "binary, type undetermined", not an error.
