The examples assume the import:

```dart
import 'package:thematic_names/thematic_names.dart';
```

### Draw names from a theme

```dart
final names = Names.stars(randomizeOnInit: false);
for (var i = 0; i < 3; ++i) {
  print(names.next.title);
}
```

```text
Aether
Aetheria
Aetheria Essence
```

Creation randomizes the order by default; pass `randomizeOnInit: false` for the deterministic curated order.

### The stream never ends

Each theme holds exactly 1000 unique names. When the stream exhausts them, it restarts automatically and — with the default `withLoopNumber` — appends the loop number, so titles stay unique across passes:

```dart
final names = Names.stars(randomizeOnInit: false);
names.skip(1000);
print(names.next.title);
```

```text
Aether 1
```

### Names with synopses

The fantasy countries theme carries a synopsis per name:

```dart
final countries = Names.fantasyCountries(randomizeOnInit: false);
final first = countries.next;
print('${first.title}: ${first.synopsis}');
```

### The full set

```dart
final names = Names.volcanos();
print(names.count);
final titles = names.all.map((r) => r.title);
```

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
