Declare an asset in `pubspec.yaml`, then convert it through extension methods:

```dart
final provider = AssetImage('assets/example.webp');
final uiImage = await provider.uiImage;
final rawPixels = await uiImage.rawRgbaImage;
final widgetImage = provider.widgetImageSync;
```
