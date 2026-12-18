The examples assume the imports:

```dart
import 'dart:io';

import 'package:image/image.dart';
import 'package:thematic_images/thematic_images.dart';
```

![Output of the example — a castle image generated from keywords](https://raw.githubusercontent.com/syrokomskyi/thematic_images/master/images/example_image.png)

The image above is the output of the example program: an openly licensed castle photograph found through Openverse, fitted to the requested size.

### Network generation

```dart
final images = NetworkImages(
  keywords: ['castle'],
  width: 1024,
  height: 768,
);

final image = await images.next;
if (image.width == 0) {
  // emptyImage arrived — the search or every download failed;
  // retry, broaden the keywords, or fall back to LocalImages
}
```

`NetworkImages` queries the documented Openverse API without a key, picks a random candidate out of twenty results, and tries up to five candidates until one downloads and decodes. Aggregated content means dead links are normal — the retry loop absorbs them.

### Offline generation

```dart
final images = LocalImages(width: 512, height: 512);
final image = await images.next;
```

`LocalImages` never touches the network: it draws from compact base64 payloads decoded lazily at runtime and resizes with cubic interpolation. The bundled scenes are deterministic procedural placeholders rather than photographs or copied artwork.

### Auditing and supplying datasets

Every bundled image carries public provenance metadata:

```dart
final asset = localImageAssets.first;
print('${asset.title}: ${asset.license}, sha256 ${asset.sha256}');
print(asset.provenance);
```

Applications that own or audit their own assets can inject them through the dataset adapter seam:

```dart
final images = LocalImages(
  width: 256,
  height: 256,
  key: 0,
  assets: [localImageAssets.first],
);
```

In the repository, `assets/local-images/manifest.json` records the canonical binary file, keywords, digest, license, source recipe, and provenance statement for each bundled asset. Tests verify that the manifest, binary WebP files, and embedded base64 payloads remain synchronized.

### Saving the result

```dart
const file = '_output/example_image.png';
final encoder = findEncoderForNamedImage(file)!;
File(file)
  ..createSync(recursive: true)
  ..writeAsBytesSync(encoder.encode(image));
```

The generator returns the `Image` type of the [`image`](https://pub.dev/packages/image) package — encoding, further transforms, and format conversion are its domain.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
