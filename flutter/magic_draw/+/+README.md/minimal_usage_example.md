```dart
final magic = MagicDraw();

magic.background.add(
  SetContentBackgroundEvent(child: Image.asset('assets/backdrop.webp')),
);
magic.aim.add(
  SetTapEffectAimEvent(
    effectBuilder: ({required context}) => MySparkle().animate().fadeOut(),
  ),
);

// in the widget tree:
Scaffold(body: magic);
```
