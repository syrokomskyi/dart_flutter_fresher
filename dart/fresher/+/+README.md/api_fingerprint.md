API fingerprint:

```dart
final options = ToolOptions()
  ..sourceFolder = 'maintenance_base'
  ..projectIds = ['id_gen']
  ..noChanges = true;

await Tool(options).freshAll();
```
