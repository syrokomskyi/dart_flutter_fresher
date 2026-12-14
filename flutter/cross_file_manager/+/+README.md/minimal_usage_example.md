```dart
final fm = await CrossFileManager.create(
  loaders: const [
    PlainAssetsLoader(),
    ZipAssetsLoader(),
    PlainUrlLoader(),
  ],
);

final text = await fm.loadString('assets/config.json');
final image = await fm.loadImageWidget('assets/hero.webp');
```
