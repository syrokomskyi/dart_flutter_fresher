The examples assume the imports:

```dart
import 'dart:typed_data';

import 'package:flutter/widgets.dart';
import 'package:flutter_image_converter/flutter_image_converter.dart';
import 'package:image/image.dart' as image;
```

### Asset image to `ui.Image`

```dart
final uiImage = await AssetImage('assets/example.webp').uiImage;
```

### Encoded bytes to a widget

```dart
final widgetImage = bytes.widgetImageSync;
```

### Package `image.Image` to PNG bytes

```dart
final pngBytes = await decodedImage.pngUint8List;
```

### `ui.Image` to an image provider

```dart
final provider = await uiImage.imageProvider;
```

### Widget image to PNG byte data

```dart
final byteData = await someImageWidget.pngByteData;
```

### Explicit raw RGBA pixels

```dart
final raw = await uiImage.rawRgbaImage;
print('${raw.width}x${raw.height}, ${raw.byteLength} bytes');

final restoredUiImage = await raw.uiImage;
```

Create a raw buffer directly when the bytes are already tightly packed red-green-blue-alpha pixels:

```dart
const width = 2;
const height = 2;
final bytes = Uint8List(width * height * 4);
final raw = bytes.asRawRgbaImage(width: width, height: height);
```

`asRawRgbaImage` does not decode PNG, JPEG, BMP, or any other file format. It only reinterprets existing pixel bytes and validates `width * height * 4` exactly.

### Rasterize `IconData`

```dart
const addIcon = IconData(0xE047, fontFamily: 'MaterialIcons');
final iconImage = await addIcon.uiImage(
  size: 48,
  color: const Color(0xFFF36000),
);
final iconPixels = await iconImage.rawRgbaImage;
```

Icon rendering has no widget context, so size, color, text direction, font variations, shadows, font weight, and blend mode are explicit parameters. The resulting `ui.Image` can use all existing conversion members.

Use the [full conversion reference](https://github.com/syrokomskyi/flutter_image_converter/blob/master/doc/conversions.md) for the complete API surface and byte contracts. Generated API documentation gives member-level signatures.
