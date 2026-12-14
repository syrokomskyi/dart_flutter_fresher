The package is pure Dart and runs wherever the Dart SDK runs.

Microsecond time IDs exceed 53 bits, so they cannot be represented exactly in a JavaScript number; prefer millisecond IDs when compiling to JavaScript. Time IDs are unique within one process, not across machines or restarts.

Transliteration tables cover Belarusian, Russian, and Ukrainian Cyrillic; other scripts need custom replacement tables through `HumanIdGenOptions`.
