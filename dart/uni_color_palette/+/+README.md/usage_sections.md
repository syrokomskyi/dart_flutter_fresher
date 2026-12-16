The examples assume the import:

```dart
import 'package:uni_color_palette/uni_color_palette.dart';
```

### Look up a color by name

```dart
final color = zeplinPalette['forrest green'];
print(color?.rgbInt8StringIntHex);
```

```text
154406
```

Name lookup returns `null` when the palette does not contain the requested exact name.

### Inspect palette metadata

```dart
print(ralPalette.name);
print(ralPalette.source);
print(ralPalette.license);
```

Every built-in palette carries metadata intended to keep provenance visible. Treat that metadata as part of the data contract.

### Iterate colors

```dart
final names = commodore64Palette.list.map((color) => color.name).join(', ');
print(names);
```

```text
black, white, red, cyan, purple, green, blue, yellow, orange, brown, light red, dark-gray, mid-gray, light green, light blue, light-gray
```

### Use indexed Commodore 64 colors

```dart
final red = commodore64Palette['red']!;
print(red.index);
```

```text
2
```
