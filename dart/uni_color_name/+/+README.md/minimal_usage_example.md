Resolve one Zeplin color in both directions:

```dart
final names = UniColorName<int>(zeplinPalette);
print(names.value('forrest green')?.rgbInt8);
print(names.name(RgbInt8Color.rgb(0x15, 0x44, 0x06)));
```

```text
1393670
forrest green
```
