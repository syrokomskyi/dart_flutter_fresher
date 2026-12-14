API fingerprint:

```dart
final network = NetworkImages(keywords: ['castle'], width: 512, height: 512);
final image = await network.next;
final offline = LocalImages(width: 512, height: 512);
final fallback = await offline.next;
```
