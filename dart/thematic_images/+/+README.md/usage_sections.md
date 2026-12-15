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

`LocalImages` never touches the network: it draws from the dataset compiled into the package and resizes with cubic interpolation.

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
