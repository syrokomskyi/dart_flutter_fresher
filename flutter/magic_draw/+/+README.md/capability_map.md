## Capability map

One widget, four layers, each driven by its own BLoC exposed as a field.

| Member | Kind | Description |
| --- | --- | --- |
| `MagicDraw` | widget | The canvas; place it like any widget, configure it through its blocs. |
| `background` | bloc | Static content beneath the effects — `SetContentBackgroundEvent`. |
| `aim` | bloc | Tap effects — `SetTapEffectAimEvent` defines the widget built at each tap. |
| `path` | bloc | Gesture-drawn paths on the canvas. |
| `mana` | bloc | A pool of particle widgets with size, layout, fill, and drain events. |
| `WrapManaLayout` | class | Lays out the mana particles in a wrapping flow. |
| `Sphere` | widget | A ready particle widget for mana pools and tap effects. |
| `SphereData` | class | Visual parameters for a sphere. |

Effect construction composes with animation packages — the example builds its particles with `flutter_animate`.
