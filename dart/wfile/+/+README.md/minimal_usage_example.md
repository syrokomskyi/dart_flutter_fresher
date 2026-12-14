Read typed content through one rooted file accessor:

```dart
final f = WFile('path/prefix');

final config = f.readAsJsonMap('map.json');
final image = f.readAsImage('photos/1.webp');
final type = f.mime('photos/1.webp');
```

Paths are segment-aware and platform-independent: `f.readAsImage(['photos', 1, 'happy.png'])` joins the segments with the correct system separator.
