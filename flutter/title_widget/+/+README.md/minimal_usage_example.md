Stack a glass title over a color backdrop:

```dart
Stack(children: [
  Container(color: Colors.deepPurple),
  const RectGlassTitle(
    text: 'Forgotten Dreams',
    effectOptions: GlassEffectOptions(blur: (12, 2)),
    textColor: Colors.white,
  ),
]);
```

The color backdrop is enough to demonstrate the frost effect; no image asset is required.
