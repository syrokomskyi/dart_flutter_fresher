API fingerprint:

```dart
final map = TileMapParser.parseTmx(tmx);
final ground = map.layerByName('Ground');
final tile = map.tileByGid(1);
```
