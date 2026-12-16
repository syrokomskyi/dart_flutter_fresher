The examples assume the import:

```dart
import 'package:uni_color_name/uni_color_name.dart';
```

### Exact lookup

```dart
final names = UniColorName<int>(zeplinPalette);
final color = names.value('forrest green');
print(color?.rgbInt8StringIntHex);
```

```text
154406
```

Use the exact names recorded in palette data. A missing or unmatched name returns `null`.

### Name an exact color value

```dart
final name = names.name(RgbInt8Color.rgb(0x15, 0x44, 0x06));
print(name);
```

```text
forrest green
```

`name` compares color channels exactly by default. It returns `null` when no palette entry matches.

### Find the nearest color

```dart
final closest = names.closest(
  RgbInt8Color.rgb(0x15, 0x44, 0x07),
  const RgbColorSqrtDistance<int>(),
);
print(closest.name);
```

```text
forrest green
```

`RgbColorSquareDistance` gives the same ordering without the square-root cost. Both are RGB channel distances, not Delta-E or another perceptually uniform metric.
