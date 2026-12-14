This is a Flutter package: image formats, the cache, and path resolution build on Flutter bindings, `flutter_cache_manager`, and `path_provider`. It does not run in a pure Dart VM program.

URL and Firebase loaders require connectivity and the corresponding platform setup; zip loaders pay an extraction cost on first access and amortize it through the cache.

The zip loaders locate archives through their underlying source loader — archive placement follows the same chain logic as the files themselves.
