The examples assume the import:

```dart
import 'package:magic_draw/magic_draw.dart';
```

![Interactive effects — particles floating over a scene, tapping spawns fading spheres](https://raw.githubusercontent.com/syrokomskyi/magic_draw/master/images/screenshots/1.gif)

The animation above is the example application: a fairy-tale backdrop, a self-refilling pool of floating particles, and a fading sphere wherever the user taps.

### Layered configuration

`MagicDraw` is created once — as a state field — and configured by events:

```dart
late final MagicDraw magic;

void initState() {
  super.initState();
  magic = MagicDraw();

  // 1. the backdrop
  magic.background.add(
    SetContentBackgroundEvent(
      child: Image.asset('assets/images/fairy_tale.webp', fit: BoxFit.cover),
    ),
  );

  // 2. a pool of 33 particles in a wrapping layout
  magic.mana
    ..add(const SetLayoutManaEvent(layout: WrapManaLayout()))
    ..add(const SetPoolSizeManaEvent(size: 33))
    ..add(const FillManaEvent(count: 33));

  // 3. what a tap spawns
  magic.aim.add(
    SetTapEffectAimEvent(
      effectBuilder: ({required BuildContext context}) =>
          Sphere(data: SphereData()).animate().fadeOut(duration: 1200.ms),
    ),
  );
}

Widget build(BuildContext context) => Scaffold(body: SafeArea(child: magic));
```

### Refilling the pool

Particles drain as effects consume them; a periodic timer is the example's way of keeping the pool alive:

```dart
Timer.periodic(const Duration(milliseconds: 2100), (timer) {
  if (!magic.mana.state.pool.isFilled) {
    magic.mana.add(const FillManaEvent());
  }
});
```

Because every layer is a BLoC, state is inspectable and effects are reproducible — the event log is the whole configuration.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
