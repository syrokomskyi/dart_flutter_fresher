Recolor an embedded one-pixel PNG with an in-memory two-color palette:

```dart
final palette = UniPalette<int>.iterableInt(
  [0xff000000, 0xffffffff],
  ColorModel.rgb,
);
final pngBytes = base64Decode(
  'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJ'
  'AAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==',
);
final image = await const Dresser().dressBytes(pngBytes, palette);
print('${image.width}x${image.height}');
```

```text
1x1
```

The embedded bytes make the smoke path reproducible without asset files. Use `UniPalette.file` and `dressFile` for real palette and image files.
