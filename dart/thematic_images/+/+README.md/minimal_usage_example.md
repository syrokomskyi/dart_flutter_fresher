Generate an offline image and inspect its dimensions:

```dart
final images = LocalImages(width: 64, height: 64);
final image = await images.next;
print('${image.width}x${image.height}');
```

```text
64x64
```

`LocalImages` uses the dataset bundled into the package, so the smoke path works without network access. Use `NetworkImages` when live Openverse search results are the desired input.
