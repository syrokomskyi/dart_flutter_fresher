## Capability map

| Member | Kind | Description |
| --- | --- | --- |
| `RectGlassTitle` | widget | Ready-made title: glass effect inside a rounded-rectangle clip. |
| `GlassTitle` | widget | Glass title without a clipping shape — clip it yourself. |
| `Title` | abstract class | The composable base: clipper plus effect, both replaceable. |
| `text` / `widget` | parameters | The title content — a string or any widget, such as an icon. |
| `GlassEffectOptions` | class | Blur strength as an `(x, y)` record. |
| `RectClipperOptions` | class | Corner radius and gradient of the rectangular clip. |
| `RectClipperView` | widget | The clip shape applied to any child — usable standalone. |
| `Clipper` / `Effect` | abstract classes | Contracts for custom shapes and custom visual effects. |
