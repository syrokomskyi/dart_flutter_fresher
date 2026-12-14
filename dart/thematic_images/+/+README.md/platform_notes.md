`next` never throws. Network failures, empty search results, and undecodable downloads all surface as the same empty image — check the output before using it, and retry or fall back deliberately.

`NetworkImages` requires connectivity and depends on the Openverse catalog; result content and licensing metadata live outside the package's control. `LocalImages` works fully offline but offers no keyword filtering.

The library itself is pure Dart over `dio` and `image` — VM, Flutter, and browser targets all compile. Encoding the result to a file needs `dart:io` and therefore excludes the browser, exactly as in the example.
