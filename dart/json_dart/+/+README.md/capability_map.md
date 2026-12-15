## Capability map

The package extends `Object`, `String`, `Vector2`, and the JSON typedefs `JsonMap` (`Map<String, dynamic>`) and `JsonList` (`List<dynamic>`). It also exposes the top-level functions `jsonEncoder` and `jsonDecoder`.

| Receiver | Member | Kind | Description |
| --- | --- | --- | --- |
| `Object` | `sjson` | getter | Formatted JSON string with a two-space indent. |
| `Object` | `sjsonInLine` | getter | Single-line JSON string. |
| `Object` | `sjsonInLineWithoutWrappers` | getter | Single-line JSON without the outermost wrapper. |
| `String` | `jsonMap` | getter | Decodes the string into a `JsonMap`. |
| `String` | `jsonList` | getter | Decodes the string into a `JsonList`. |
| `String` | `sjsonWithoutWrappers` | getter | Strips the outermost wrapper and the common indentation of a JSON string. |
| `JsonMap` | `blured()` | method | Returns a copy with string values masked when the key contains a secret-like fragment. |
| `JsonMap` | `jsonWithSignificantFields` | getter | Returns a copy without proto3-style default values; recurses into nested maps. |
| `JsonMap` | `sJsonWithSignificantFields` | getter | JSON-encoded string form of `jsonWithSignificantFields`. |
| `JsonMap` | `sjsonWithoutWrappers` | getter | Convenience shortcut through the string form. |
| `JsonList` | `sjsonWithoutWrappers` | getter | Convenience shortcut through the string form. |
| `Vector2` | `json` | getter | Encodes the vector as a `[x, y]` list. |
| library | `jsonEncoder` | function | Encodes a value with configurable indent and `toEncodable`. |
| library | `jsonDecoder` | function | Decodes a JSON string through `dart:convert`. |
