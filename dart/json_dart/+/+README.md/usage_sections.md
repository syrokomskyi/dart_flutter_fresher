The examples assume the import:

```dart
import 'package:json_dart/json_dart.dart';
```

### Pretty-print an object as JSON

```dart
print({'answer': 42, 'ok': true}.sjson);
```

```json
{
  "answer": 42,
  "ok": true
}
```

Use `sjsonInLine` for a single-line form. Objects without a JSON representation fall back to their `toString()`; `Vector2` from `vector_math` encodes as a `[x, y]` list.

### Decode a JSON string

```dart
final map = '{"answer": 42}'.jsonMap;
final list = '[1, 2, 3]'.jsonList;
```

### Blur secret-like fields

```dart
final sanitized = {'api_key': '12345-my-key-value', 'user': 'ada'}.blured();
print(sanitized);
```

```text
{api_key: ******************, user: ada}
```

A field is masked when its key contains one of the fragments `key`, `passw`, `psw`, or `secret`; pass `nameContains` to `blured` to use your own fragments. Masking replaces every character of a string value with the replacer, so the length of the original value remains visible.

### Keep significant fields only

```dart
const json = <String, dynamic>{
  'null': null,
  'false_bool': false,
  'ok': true,
  'zero_int': 0,
  'empty_string': '',
  'empty_list': <int>[],
  'empty_map': <String, dynamic>{},
};
print(json.jsonWithSignificantFields);
```

```text
{ok: true}
```

The removal follows the proto3 default-value rules and recurses into nested maps. Use `sJsonWithSignificantFields` for the JSON-encoded string form.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
