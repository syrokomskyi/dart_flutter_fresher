API fingerprint:

```dart
final fm = await CrossFileManager.create(
  loaders: const [PlainAssetsLoader(), ZipAssetsLoader()],
);

final text = await fm.loadString('assets/config.json');
```
