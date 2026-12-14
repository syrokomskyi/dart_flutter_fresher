Configure the layer blocs with a color backdrop and a package-provided particle, then place the canvas in the widget tree:

```dart
final magic = MagicDraw();
final sphere = Sphere(data: SphereData(), width: 32, height: 32);

magic.background.add(
  SetContentBackgroundEvent(child: Container(color: Colors.black)),
);
magic.aim.add(
  SetTapEffectAimEvent(effectBuilder: ({required context}) => sphere),
);

// In the widget tree:
Scaffold(body: magic);
```

The color backdrop avoids any dependency on pre-existing image assets.
