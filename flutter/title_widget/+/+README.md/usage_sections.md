The examples assume the import:

```dart
import 'package:title_widget/title_widget.dart';
```

![Glass titles over a backdrop — text and icon variants](https://raw.githubusercontent.com/syrokomskyi/title_widget/master/images/screenshots/1.gif)

The animation above is the example application: a cover image frosted through two titles, one carrying text and one carrying an icon.

### Text titles

```dart
final background = Image.asset('assets/images/1.webp');
const title = RectGlassTitle(
  text: 'Forgotten Dreams',
  effectOptions: GlassEffectOptions(blur: (12, 2)),
  textColor: Colors.white,
);

return Stack(children: [background, title]);
```

### Widget titles

Any widget frosts the same way — icons included:

```dart
const title = RectGlassTitle(
  widget: Icon(Icons.hiking, color: Colors.white),
  effectOptions: GlassEffectOptions(blur: (12, 2)),
);

return Stack(children: [background, title]);
```

### Tuning blur and shape

Blur is an `(x, y)` record — horizontal and vertical strengths tuned separately, `(2, 2)` by default. Corner radius and gradient live in `RectClipperOptions`; a title with neither clipper nor effect customization is `GlassTitle`, ready for shapes you define yourself through the `Clipper` and `Effect` contracts.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
