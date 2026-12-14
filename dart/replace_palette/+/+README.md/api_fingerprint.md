API fingerprint:

```dart
final palette = UniPalette<int>.file('my_palette.json', ColorModel.rgb);
final dresser = const Dresser();
final image = await dresser.dressFile(File('source.webp'), palette);
```
