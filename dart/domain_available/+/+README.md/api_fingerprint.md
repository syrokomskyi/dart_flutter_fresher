API fingerprint:

```dart
final checker = DomainAvailable('openai.com');
final checked = await checker.firstRegisteredStatus();
final status = checked.registeredStatus;
```
