Use the library to copy a Spine folder and scale the copy:

```dart
final tools = SpineAnimationTools('./assets/owl');
await tools.copy('./_output/owl_75');
await tools.scale(0.75);
```

Or drive the same operations from the command line — see the usage examples below.
