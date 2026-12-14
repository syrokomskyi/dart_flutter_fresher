Pump an in-memory byte list into Base64 through the `|` operator:

```dart
final base64 = <int>[1, 2, 3].o | const Base64String().o;
print(base64);
```

```text
AQID
```

The data wrapped in `.o` flows through the pump chain and comes out typed on the other side.
