API fingerprint:

```dart
final provider = AssetImage('assets/example.webp');

final uiImage = await provider.uiImage;
final pngBytes = await provider.pngUint8List;
final widgetImage = provider.widgetImageSync;
```
