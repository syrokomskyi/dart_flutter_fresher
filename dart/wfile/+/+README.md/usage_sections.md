The examples assume the import:

```dart
import 'package:wfile/wfile.dart';
```

### Read files

```dart
final f = WFile('example/data');

f.readAsText('notes.txt');
f.readAsJsonMap('config.json');
f.readAsImage('photos/happy.png');
f.readAsXml('layout.xml');
```

### Write files

```dart
f.writeAsText('hello', 'out/notes.txt');
f.writeAsBytes(bytes, 'out/raw.bin');
f.writeAsImage(image, 'out/copy.webp');
```

`writeAsImage` picks the encoder from the file extension, so `copy.webp` writes WebP and `copy.png` writes PNG.

### Copy files

```dart
f.copy('path/source.webp', 'path/destination.webp');
```

### Identify file types

```dart
final f = WFile('image.webp');

f.image();   // true
f.text();    // false
f.mime();    // image/webp
```

`mime` resolves the type from the file extension when the extension is known; otherwise it scans the content and reports `text` for printable files or an empty string for binary ones.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
