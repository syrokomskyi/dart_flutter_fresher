The package depends on `dart:io` and runs on the Dart VM — command-line and server. It does not compile for the browser.

Reads and writes are synchronous. Large files load fully into memory, which makes the pipeline a fit for small assets rather than streaming media.

The `|` operator resolves directions through a fixed switch inside the package: a conversion missing from the capability map throws `UnimplementedError`. Custom pumps cannot be registered from outside today; adding a direction means extending the package itself.
