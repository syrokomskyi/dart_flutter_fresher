The examples assume the imports:

```dart
import 'package:id_gen/id_gen.dart';
import 'package:id_gen/id_gen_helpers.dart';
```

### Random UUIDs

```dart
print([for (var i = 0; i < 2; ++i) genUuid]);
```

```text
[4c48329b-2c1b-4534-b649-1a462626bcd4, a1afafe2-d57a-46ae-9f27-7e42dc936475]
```

### Human-readable slugs

```dart
final gen = HumanIdGen(options: HumanIdGenOptions(lowerCase: true));
print(gen.get('Тема статті чи назва курсу'));
```

```text
tema-stati-chy-nazva-kursu
```

The default replacement tables transliterate Belarusian, Russian, and Ukrainian Cyrillic letters to Latin; spaces and underscores become the separator, non-word characters collapse into it, and repeated characters are squeezed. `HumanIdGenOptions` controls the separator (empty or one character), casing, trimming, and custom replacement or removal tables. `HumanIdGen.next` is unsupported: a human-readable identifier is derived from source text, so call `get(source)` explicitly. Missing or non-string source values are rejected with `ArgumentError`.

### Incremental and decremental integers

```dart
final up = TransitIdGen();
print([for (var i = 0; i < 4; ++i) up.next]);

final down = TransitIdGen(1050, -50);
print([for (var i = 0; i < 4; ++i) down.next]);
```

```text
[1, 2, 3, 4]
[1000, 950, 900, 850]
```

### Time-based integers

```dart
print(genTimeId);       // milliseconds
print(genTimeIdMicro);  // microseconds
```

```text
1705954581187
1705954581188687
```

Each call is guaranteed to return a value greater than the previous one within the process; the generator remembers the last emitted value even if the wall clock moves backwards.

### Add `hid` and `uid` to any class

```dart
class Quant with HasStringIdMix {
  Quant({String? hid, String? uid}) {
    this.hid = hid;
    this.uid = uid;
  }
}

print(Quant().id);
print(Quant(hid: 'aerwyna').id);
```

```text
92e6ee3e-537a-4dd3-b4e9-06b8fd366469
aerwyna
```

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
