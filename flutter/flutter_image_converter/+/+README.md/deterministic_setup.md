### Deterministic setup

Install the package:

```sh
flutter pub add flutter_image_converter
```

Import byte decoding, the Flutter widget types, and the package:

```dart
import 'dart:convert';
import 'package:flutter/widgets.dart';
import 'package:flutter_image_converter/flutter_image_converter.dart';
```

Inside an asynchronous function, decode the embedded one-pixel PNG and convert it through the extension API:

```dart
final pngBytes = base64Decode(
  'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJ'
  'AAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==',
);
final uiImage = await pngBytes.uiImage;
```

The embedded PNG makes this smoke test reproducible without adding asset files. For a real asset, declare it in `pubspec.yaml`:

```yaml
flutter:
  assets:
    - assets/example.webp
```

Then convert the asset through the same extension API:

```dart
final provider = AssetImage('assets/example.webp');
final assetUiImage = await provider.uiImage;
```

A runnable application using bundled WebP assets is available in [example/](https://github.com/syrokomskyi/flutter_image_converter/tree/master/example). Its README gives the exact run commands.
