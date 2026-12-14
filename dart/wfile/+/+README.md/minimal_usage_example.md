Create a tiny JSON fixture, then read it through the typed accessor:

```dart
final root = Directory('_output/wfile_demo')..createSync(recursive: true);
File('${root.path}/map.json').writeAsStringSync('{"answer": 42}');

final files = WFile(root.path);
print(files.readAsJsonMap('map.json'));
```

```text
{answer: 42}
```

The fixture is created by the example itself, so no pre-existing data files are required.
