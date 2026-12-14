Draw unique names from a theme:

```dart
final names = Names.stars(randomizeOnInit: false);
for (var i = 0; i < 3; ++i) {
  print(names.next.title);
}
```

```text
Aether
Aetheria
Aetheria Essence
```
