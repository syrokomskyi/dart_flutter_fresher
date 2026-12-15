The library imports `dart:io` for its file entry points and therefore runs on the Dart VM and Flutter, not in the browser — even though the byte- and image-level operations are platform-neutral.

`dressBytes` throws `FormatException` when the `image` package cannot decode the supplied bytes. File-system failures from `dressFile` are not hidden or converted.

Recoloring is a per-pixel nearest-color search: cost scales with pixel count, and the cache pays off exactly when the source reuses colors — photographic sources with millions of distinct colors are the slow path.

The distance strategy decides what "nearest" means. The default squared-RGB distance is fast and model-naive; perceptual uniformity is a property of the distance and palette model you choose, not of the package.
