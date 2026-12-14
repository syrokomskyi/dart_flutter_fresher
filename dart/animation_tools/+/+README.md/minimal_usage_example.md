Create a minimal Spine fixture, then copy and scale it:

```dart
final dir = Directory('_output/owl_demo/owl')..createSync(recursive: true);
File('${dir.path}/owl.json').writeAsStringSync(
  '{"skeleton":{"x":0,"y":0,"width":1,"height":1},"bones":[{"name":"root"}],"animations":{"idle":{}}}',
);
File('${dir.path}/owl.atlas').writeAsStringSync(
  'owl.webp\nsize: 1, 1\nformat: RGBA8888\nfilter: Linear, Linear\nrepeat: none\nregion\n  rotate: false\n  xy: 0, 0\n  size: 1, 1\n  orig: 1, 1\n  offset: 0, 0\n  index: -1\n',
);
File('${dir.path}/owl.webp').writeAsBytesSync(base64Decode(
  'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJ'
  'AAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==',
));

final tools = SpineAnimationTools(dir.path);
await tools.copy('_output/owl_demo/owl_scaled');
await tools.scale(2);
```

The embedded one-pixel PNG and the generated fixture make the smoke path reproducible without pre-existing assets. Use a real Spine folder for production animation work.
