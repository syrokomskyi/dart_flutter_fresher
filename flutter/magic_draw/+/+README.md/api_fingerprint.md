API fingerprint:

```dart
final magic = MagicDraw();
final sphere = Sphere(data: SphereData(), width: 32, height: 32);
magic.aim.add(SetTapEffectAimEvent(
  effectBuilder: ({required context}) => sphere,
));
```
