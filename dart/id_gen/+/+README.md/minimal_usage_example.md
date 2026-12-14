Generate a random UUID and a human-readable slug:

```dart
print(genUuid);

final gen = HumanIdGen(options: HumanIdGenOptions(lowerCase: true));
print(gen.get('Тема статті чи назва курсу'));
```

```text
4c48329b-2c1b-4534-b649-1a462626bcd4
tema-stati-chy-nazva-kursu
```
