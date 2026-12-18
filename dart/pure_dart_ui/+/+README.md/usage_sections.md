The examples assume the import:

```dart
import 'package:pure_dart_ui/pure_dart_ui.dart';
```

### Colors

```dart
const color = Color(0xFFAABBCC);
print(color);
```

```text
Color(alpha: 1.0000, red: 0.6667, green: 0.7333, blue: 0.8000, colorSpace: ColorSpace.sRGB)
```

### Geometry

```dart
print(const Offset(3, 4).distance);
print(const Size(10, 20));
print(const Rect.fromLTWH(0, 0, 100, 50));
```

```text
5.0
Size(10.0, 20.0)
Rect.fromLTRB(0.0, 0.0, 100.0, 50.0)
```

### Locales

```dart
const locale = Locale.fromSubtags(
  languageCode: 'zh',
  scriptCode: 'Hans',
  countryCode: 'CN',
);
print(locale);
print(locale.toLanguageTag());
print(const Locale('iw').languageCode);
```

```text
zh_Hans_CN
zh-Hans-CN
he
```

### Interpolation helpers

```dart
print(lerpDouble(0, 10, 0.5));
print(clampDouble(15, 0, 10));
```

```text
5.0
10.0
```

### Unblocking server and CLI use of Flutter-bound packages

A package that only uses `dart:ui` for these foundation types can often run on the VM by swapping the import line `dart:ui` for `package:pure_dart_ui/pure_dart_ui.dart`. The same trick applies to your own shared libraries.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
