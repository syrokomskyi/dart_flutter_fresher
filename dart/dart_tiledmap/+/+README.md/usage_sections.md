The examples assume the import:

```dart
import 'package:dart_tiledmap/dart_tiledmap.dart';
```

### Parse TMX

Use `TileMapParser.parseTmx` for a TMX document already available as a string. The quick-start example is self-contained and prints the parsed dimensions and inventory.

### Parse Tiled JSON

Use `TileMapParser.parseJson` for a Tiled JSON document:

```dart
final map = TileMapParser.parseJson(jsonString);
print(map.layers.map((layer) => layer.name).join(', '));
```

Both formats produce the same `TiledMap` object model.

### Inspect layers and tiles

```dart
final ground = map.layerByName('Ground');
final tilesets = map.tilesets.map((tileset) => tileset.name).toList();
final tile = map.tileByGid(1);
```

`layerByName` searches nested groups recursively and throws `ArgumentError` when the layer is absent. `tileByGid` returns explicit tile metadata for a global id, or `null` when the owning tileset does not define that tile entry; gid `0` is the empty-tile placeholder.

### External tilesets

TMX files can reference external `.tsx` tilesets. The core library deliberately does not decide how files or assets are loaded. On the Dart VM, opt into the file-backed adapter:

```dart
import 'package:dart_tiledmap/dart_tiledmap_io.dart';

final map = await TiledMap.fromString(
  tmxString,
  (key) => FileTsxProvider.parse(key, basePath: 'assets/maps'),
);
```

`basePath` resolves where the file is read from; the original Tiled `source` key is still used to match the provider to the map. Omit `basePath` when keys are already correct relative to the process working directory, or pass absolute paths.

Flutter, web, test, and asset-driven applications can implement `TsxProvider` directly and pass any provider function to `TiledMap.fromString`:

```dart
final map = await TiledMap.fromString(
  tmxString,
  (key) async => loadTsxProviderFor(key),
);
```

`loadTsxProviderFor` is application-owned: it may read assets, files, network resources, or bundled test fixtures depending on the host application.
