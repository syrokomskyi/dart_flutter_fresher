## Capability map

The package parses Tiled map documents into a mutable object graph. Geometry and color value types come from the re-exported `pure_dart_ui` package, so the parser remains usable outside Flutter.

| Member | Kind | Description |
| --- | --- | --- |
| `TileMapParser.parseTmx` | static method | Parses TMX XML into a `TiledMap`; accepts external `TsxProvider` instances. |
| `TileMapParser.parseJson` | static method | Parses Tiled JSON into the same `TiledMap` object model. |
| `TiledMap` | class | Map dimensions, orientation, render order, tilesets, layers, properties, and lookup helpers such as `layerByName` and `tileByGid`. |
| `TiledMap.fromString` | constructor helper | Parses TMX after resolving external tileset references through a caller-provided provider function. |
| `TileLayer` / `ObjectGroup` / `ImageLayer` / `Group` | layer classes | Concrete layer models, including tile data, objects, images, nested groups, visibility, offsets, opacity, and parallax metadata. |
| `Tileset` / `Tile` / `TiledImage` | classes | Tileset metadata, per-tile properties, animation frames, images, terrain, grids, and Wang-set data. |
| `TiledObject` / `Text` | classes | Object-layer geometry and text objects. |
| `Property` / `CustomProperties` | classes | Typed custom properties parsed from Tiled map, layer, tileset, tile, and object nodes. |
| `Gid` / `Flips` | classes | Global tile identifiers plus horizontal, vertical, and diagonal flip flags. |
| `TsxProvider` | abstract class | Consumer-implemented source for external `.tsx` tileset data. |
| `FileTsxProvider` | class in `dart_tiledmap_io.dart` | Optional Dart VM file-backed `TsxProvider` with explicit base-path resolution. |
| `Parser` / `XmlParser` / `JsonParser` | parser adapters | Low-level format abstraction used by the object-model parsers. |

The package does not render maps. It supplies the parsed representation that a renderer or game engine can consume.
