### Deterministic setup

Install the package:

```sh
flutter pub add flutter_image_converter
```

Import the Flutter widget types and the package:

```dart
import 'package:flutter/widgets.dart';
import 'package:flutter_image_converter/flutter_image_converter.dart';
```

Declare an image asset in `pubspec.yaml`, then convert it through extension methods:

```dart
final provider = AssetImage('assets/example.webp');
final uiImage = await provider.uiImage;
final widgetImage = provider.widgetImageSync;
```
