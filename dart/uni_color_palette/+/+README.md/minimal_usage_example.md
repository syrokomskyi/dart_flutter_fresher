Look up one color in the Zeplin palette:

```dart
final palette = zeplinPalette;
final color = palette['forrest green']! as RgbInt8Color;
print('${palette.name}: ${palette.count} colors');
print('forrest green #${color.rgbInt8StringIntHex}');
```

```text
Zeplin: 949 colors
forrest green #154406
```
