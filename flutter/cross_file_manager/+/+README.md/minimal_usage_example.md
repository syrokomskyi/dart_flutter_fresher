Create `assets/config.json` with this content:

```json
{"answer": 42}
```

Declare it in `pubspec.yaml`:

```yaml
flutter:
  assets:
    - assets/config.json
```

Then load it through the asset loader:

```dart
final fm = await CrossFileManager.create(
  loaders: const [PlainAssetsLoader()],
);
final text = await fm.loadString('assets/config.json');
print(text);
```

The explicit fixture and asset declaration make the smoke path reproducible inside a Flutter project.
