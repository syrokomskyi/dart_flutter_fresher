This is a Flutter widget package; the frosted effect builds on `dart:ui` image filters through the `glass` package. It targets Flutter applications and does not apply to pure Dart programs.

Backdrop blur is a GPU-screen-space effect: several large blurred titles in one scene cost real frame time, especially on low-end devices. Prefer one title per viewport region and modest blur radii.

The widget is content-agnostic — text sizing, scaling, and localization stay with the surrounding application, exactly as with a plain `Text` widget.
