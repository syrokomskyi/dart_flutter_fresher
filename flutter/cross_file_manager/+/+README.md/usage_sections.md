The examples assume the import:

```dart
import 'package:cross_file_manager/cross_file_manager.dart';
```

### How a request travels

![Request–response flow through the loader chain](https://raw.githubusercontent.com/syrokomskyi/cross_file_manager/master/images/request_response.webp)

A load request walks the chain in order: each loader either produces the file or declines, and the first hit is cached and returned.

![Direct path resolution](https://raw.githubusercontent.com/syrokomskyi/cross_file_manager/master/images/direct_path_to_file.webp)

With cache-aware loaders, a repeated request short-circuits to the cached copy:

![Direct path resolution with cache](https://raw.githubusercontent.com/syrokomskyi/cross_file_manager/master/images/direct_path_to_file_with_cache.webp)

Zip loaders add one indirection: the archive itself is fetched by the underlying source, and the requested file is extracted from it — the way to ship thousands of small files as one download.

![Path resolution through a zip archive](https://raw.githubusercontent.com/syrokomskyi/cross_file_manager/master/images/zip_path_to_file.webp)

### Configuring the chain

The constructor order defines the fallback order — assets first, then zip archives inside assets, then the filesystem, then the network:

```dart
final fm = await CrossFileManager.create(
  loaders: const [
    PlainAssetsLoader(),
    ZipAssetsLoader(),
    PlainFileLoader(),
    ZipFileLoader(),
    PlainUrlLoader(),
  ],
);
```

When the file is absent from assets, the next loader tries; when a level overrides a bundled file, placing `PlainFileLoader` first makes the override win. A custom source — Google Drive, Dropbox, an in-house CDN — joins the chain by subclassing `Loader`.

### Loading files

```dart
final text = await fm.loadString(path);
final file = await fm.loadFile(path);
final uiImage = await fm.loadImageUi(path);
final widget = await fm.loadImageWidget(path);
```

### Cache control

```dart
if (!await fm.existsInCache(path)) {
  await fm.warmUp(path);
}
```

`warmUp` pulls a file into cache before it is needed — the right tool for splash-screen prefetching.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
