The package is pure Dart and runs wherever the Dart SDK runs.

Microsecond time IDs exceed 53 bits, so they cannot be represented exactly in a JavaScript number; prefer millisecond IDs when compiling to JavaScript. Time IDs are monotonic within one process, not across machines, isolates, or restarts.

Transliteration tables cover Belarusian, Russian, and Ukrainian Cyrillic; other scripts need custom replacement tables through `HumanIdGenOptions`. `HumanIdGen` is a transformation rather than a source-less generator: it does not invent text, so `next` throws `UnsupportedError` and `get` requires a string source.
