## Capability map

| Member | Kind | Description |
| --- | --- | --- |
| `CrossFileManager` | class | Entry point; created with an ordered loader chain. |
| `loadString` | method | File content as a string. |
| `loadFile` | method | File content as a `File`. |
| `loadImageUi` | method | Decoded `dart:ui` image. |
| `loadImageWidget` | method | Flutter `Image` widget. |
| `exists` | method | Whether any loader can find the path. |
| `existsInCache` | method | Whether the path is already cached. |
| `warmUp` | method | Loads a file into cache ahead of need. |
| `PlainAssetsLoader` | loader | Files bundled as Flutter assets. |
| `ZipAssetsLoader` | loader | Files inside zip archives bundled as assets. |
| `PlainFileLoader` | loader | Files on the local filesystem. |
| `ZipFileLoader` | loader | Files inside zip archives on the filesystem. |
| `PlainUrlLoader` | loader | Files downloaded from URLs. |
| `ZipUrlLoader` | loader | Files inside zip archives downloaded from URLs. |
| `PlainFirebaseLoader` | loader | Files in Firebase storage. |
| `ZipFirebaseLoader` | loader | Files inside zip archives in Firebase storage. |
| `CachedPlainFirebaseLoader` | loader | Firebase variant keeping downloads in cache. |
| `CachedZipFirebaseLoader` | loader | Zip-Firebase variant keeping downloads in cache. |
| `Loader` | abstract class | Contract for custom loaders — any data source can join the chain. |
| `AssetsCrossFileManager` | class | Ready-made singleton manager over plain and zip assets. |
