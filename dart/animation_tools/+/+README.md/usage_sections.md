The tool expects a naming convention: inside the animation folder `NAME`, the three Spine files are `NAME.atlas`, `NAME.json`, and `NAME.webp`.

![A Spine animation processed by the tool — the owl test fixture](https://raw.githubusercontent.com/syrokomskyi/animation_tools/master/test/data/owl/owl.webp)

The image above is the texture of the owl fixture shipped in `test/data` — a real animation the test suite copies, scales, and edits.

### Library use

The examples assume the import:

```dart
import 'package:animation_tools/spine/spine_animation_tools.dart';
```

```dart
final tools = SpineAnimationTools('./assets/owl');
await tools.check();

await tools.copy('./_output/owl_75');
await tools.scale(0.75);
await tools.moveAnimation('idle', 'idle_1');
await tools.leaveAnimations(['walk', 'run']);
```

`check` validates that all three files exist and that the atlas references the texture before any mutating operation.

### Command-line use

The same operations are exposed as options of the executable in `bin/main.dart`:

```sh
dart run bin/main.dart --source path/to/owl --copy path/to/owl_copy --scale 0.75
dart run bin/main.dart --source path/to/owl --move_animation 'idle idle_1'
dart run bin/main.dart --source path/to/owl --leave_animations 'idle walk run'
```

Options chain in one invocation: copy and scale compose, as in the first example. The executable ships inside the package rather than as a published standalone binary; the library API is the surface intended for dependent applications.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
