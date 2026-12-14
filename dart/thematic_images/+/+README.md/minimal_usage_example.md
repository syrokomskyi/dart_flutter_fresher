Generate an image by keyword and save it:

```dart
final images = NetworkImages(keywords: ['castle']);
final image = await images.next;

final bytes = findEncoderForNamedImage('castle.png')!.encode(image);
File('castle.png').writeAsBytesSync(bytes);
```
