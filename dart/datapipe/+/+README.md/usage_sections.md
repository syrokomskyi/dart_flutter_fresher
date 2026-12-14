The examples assume the imports:

```dart
import 'dart:io';

import 'package:datapipe/datapipe.dart';
```

### File to bytes and on to Base64

```dart
final file = File('./example/1.webp');
final base64 = file.o | <int>[].o | const Base64String().o;
print(base64);
```

Pumps chain: each `|` takes the output type of the previous stage as its input type.

### Bytes back to a file

```dart
final input = File('./example/1.webp');
final output = File('./_output/copy.webp');
input.o | <int>[].o | output.o;
```

### Embed a file as a Dart constant

```dart
final r = File('logo.webp').o | const DartConstListInt().o;
print((r.data as DartConstListInt).data.substring(0, 30));
```

```text
const data = <int>[82,73,70,70,...
```

The generated source is a compilable Dart constant — a way to bake small binary assets directly into a binary or a generated library.

### Embed a directory with tags

```dart
final r = Directory('assets').o | const DartConstTagsBytes().o;
```

Every file becomes a `(tags, bytes)` record where tags are the underscore-separated parts of the file name — `red_circle.webp` yields `["red", "circle"]`. Pass `DartConstTagsBytesOptions` through `.oo(...)` to control the variable name, header, footer, extension filter, and comments.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
