Declare an image asset in `pubspec.yaml`, then convert it through extension methods:

```dart
final provider = AssetImage('assets/example.webp');
final uiImage = await provider.uiImage;
final widgetImage = provider.widgetImageSync;
```
