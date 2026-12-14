Blur secret-like fields in a map and print the result:

```dart
final sanitized = {'api_key': '12345-my-key-value', 'ok': true}.blured();
print(sanitized);
```

```text
{api_key: ******************, ok: true}
```
