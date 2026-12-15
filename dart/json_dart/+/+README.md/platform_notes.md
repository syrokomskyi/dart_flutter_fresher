The package is pure Dart and runs wherever the Dart SDK runs.

`blured` matches keys by substring, so a key like `monkey` matches the fragment `key`; pass explicit `nameContains` fragments when your schema needs narrower matching. Masking applies to string values at the top level of the map — nested maps are not recursed.

Encoding of types without a JSON representation falls back to `toString()`. Pass a custom `toEncodable` to `jsonEncoder` when your model types need their own encoding.

`sjsonWithoutWrappers` expects a matching outer object, array, or string wrapper after edge whitespace is trimmed; malformed or unclosed wrappers throw `FormatException`.
