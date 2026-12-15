The examples assume the imports:

```dart
import 'dart:io';

import 'package:image/image.dart';
import 'package:replace_palette/replace_palette.dart';
import 'package:uni_color_name/uni_color_name.dart';
```

### What the transformation looks like

The source image — a colorful swirl:

![Source image — a colorful swirl](https://raw.githubusercontent.com/syrokomskyi/replace_palette/master/images/colorful_swirl.webp)

Recolored to the Faber-Castell 36 palette:

![Result with the Faber-Castell 36 palette](https://raw.githubusercontent.com/syrokomskyi/replace_palette/master/images/colorful_swirl_faber_castell_36.png)

Recolored to a black-and-white palette:

![Result with the black-and-white palette](https://raw.githubusercontent.com/syrokomskyi/replace_palette/master/images/colorful_swirl_black_white.png)

The palette alone decides the character of the output: the same source reads as a colored-pencil drawing or as high-contrast monochrome.

### Palette files

A palette is a JSON array of RGB triplets:

```json
[
  [0, 0, 0],
  [255, 255, 255]
]
```

Load it through `UniPalette` from the `uni_color_name` package, naming the color model the triplets are expressed in.

### Recoloring images

```dart
final palette = UniPalette<int>.file('palettes/faber_castell_36.json', ColorModel.rgb);

// from a file — any format the `image` package decodes
final image = await const Dresser().dressFile(File('colorful_swirl.webp'), palette);

// from bytes already in memory
final image2 = await const Dresser().dressBytes(bytes, palette);

File('result.png').writeAsBytesSync(encodePng(image));
```

`dress` mutates and returns the supplied decoded image: RGB channels are replaced in place, alpha is preserved, and the caller picks the output encoder. Channel values are normalized, so non-indexed 8-bit, 16-bit, and floating-point RGB/RGBA images keep their storage format while their colors are compared in the palette's 8-bit RGB space. Grayscale sources are promoted in place to RGB or RGBA because one- and two-channel storage cannot represent a colored palette. Indexed images keep their pixel indices; their palette entries are recolored. Animated multi-frame sources are recolored frame by frame.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
