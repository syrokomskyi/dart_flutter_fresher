Pump a file into a byte list through the `|` operator:

```dart
final r = File('1.webp').o | <int>[].o;
print((r.data as List<int>).length);
```

The data wrapped in `.o` flows through the pump chain and comes out typed on the other side.
