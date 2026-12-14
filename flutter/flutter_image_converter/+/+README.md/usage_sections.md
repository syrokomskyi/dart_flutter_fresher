The examples assume the imports:

```dart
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

Use the [full conversion reference](https://github.com/syrokomskyi/flutter_image_converter/blob/master/docs/conversions.md) for the complete API surface and byte contracts. Generated API documentation gives member-level signatures.
