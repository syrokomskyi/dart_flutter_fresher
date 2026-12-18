Use the familiar `dart:ui` types without Flutter:

```dart
print(const Color(0xFFAABBCC));
print(const Offset(3, 4).distance);
print(const Rect.fromLTWH(0, 0, 100, 50));
print(const Locale.fromSubtags(languageCode: 'zh', scriptCode: 'Hans', countryCode: 'CN').toLanguageTag());
```

```text
Color(alpha: 1.0000, red: 0.6667, green: 0.7333, blue: 0.8000, colorSpace: ColorSpace.sRGB)
5.0
Rect.fromLTRB(0.0, 0.0, 100.0, 50.0)
zh-Hans-CN
```
