The examples assume the import:

```dart
import 'package:uni_color_model/uni_color_model.dart';
```

### Convert hex strings

```dart
final rgb = '0a1b2c'.rgbInt8ToRgbInt8Color;
print(rgb.rgbInt8StringIntHex);
print(rgb.argbInt8StringIntHex);
```

```text
0a1b2c
ff0a1b2c
```

RGB-to-ARGB conversion adds an opaque `0xff` alpha channel.

### Convert integers and channel lists

```dart
final color = 0x1805db.rgbInt8ToRgbInt8Color;
print(color.int24Hex);
print(color.rgbInt8ListIntBits);
```

```text
1805db
[24, 5, 219]
```

### Construct a palette in memory

```dart
final palette = UniPalette<int>.iterableInt(
  [0xff000000, 0xffffffff],
  ColorModel.rgb,
);
print(palette.count);
```

```text
2
```

A palette must contain at least two colors.

### Load a palette file

`UniPalette.file` reads a JSON list of rows on platforms with file-system access. Each row must contain either three RGB int8 channels or four ARGB int8 channels; three-channel rows become opaque colors.

```dart
final palette = UniPalette<int>.file(
  'colors.json',
  ColorModel.rgb,
);
```

File I/O is available only when `dart:io` is available. Web and WebAssembly consumers can use the in-memory constructors with palette data loaded through their own platform channel; validate input data before relying on it as a trusted palette.
