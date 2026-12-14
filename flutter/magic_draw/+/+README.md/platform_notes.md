This is a Flutter widget package built on `flutter_bloc`; it targets Flutter applications on every Flutter platform and does not apply to pure Dart programs.

The package supplies the orchestration — layers, events, particle pool — while the visuals come from the widgets you inject. Performance scales with how heavy those widgets are: hundreds of simultaneously animating particles cost what they cost in any Flutter scene.

Tap-effect builders and particle widgets compose freely with animation packages such as `flutter_animate`, which the example uses and which is not required by the package itself.
