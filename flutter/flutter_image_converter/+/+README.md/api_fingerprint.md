API fingerprint:

```dart
final provider = AssetImage('assets/example.webp');

final uiImage = await provider.uiImage;
final rawPixels = await uiImage.rawRgbaImage;
final pngBytes = await provider.pngUint8List;
final widgetImage = provider.widgetImageSync;
```
