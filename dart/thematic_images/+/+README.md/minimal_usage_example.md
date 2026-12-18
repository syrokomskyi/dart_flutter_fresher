Generate a repeatable offline image and inspect its dimensions:

```dart
final images = LocalImages(width: 64, height: 64, key: 0);
final image = await images.next;
print('${image.width}x${image.height}');
```

```text
64x64
```

`LocalImages` uses the compact procedural dataset bundled into the package, so the smoke path works without network access; the explicit key selects the same source image within one package version. Use `NetworkImages` when live Openverse search results are the desired input.
