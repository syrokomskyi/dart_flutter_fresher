## Capability map

One format family — [Spine](https://esotericsoftware.com) skeleton JSON, texture atlas, and image files — processed as one coherent unit.

| Member | Kind | Description |
| --- | --- | --- |
| `SpineAnimationTools` | class | Entry point bound to one animation folder; validates structure with `check`. |
| `copy` | method | Copies the folder, renaming the animation files inside when the folder name changes. |
| `scale` | method | Rescales the texture image, atlas regions, and skeleton geometry by a numeric factor. |
| `moveAnimation` | method | Renames one animation inside the skeleton. |
| `removeAnimation` | method | Deletes one animation and its references. |
| `leaveAnimations` | method | Filters the skeleton down to a named set of animations. |
| `delete` | method | Removes the animation folder. |
| `bin/main.dart` | executable | CLI front end exposing the same operations as `--`-options. |
