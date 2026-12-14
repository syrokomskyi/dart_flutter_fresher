The examples assume the import:

```dart
import 'package:astronomical_measurements/astronomical_measurements.dart';
```

### Convert across scales

```dart
final u = Unit.parsec(12);
print('$u = ${u.toLightYear} = ${u.toKilometre}');
```

```text
12.0 pc = 39.138765325920005 ly = 370281443951481.56 km
```

### Arithmetic with mixed scales

```dart
final sum = Unit.lightYear(1) + Unit.parsec(1);
print(sum);
```

```text
4.26156377716 ly
```

The right operand converts into the scale of the left operand before the operation.

### Compound distances

```dart
final d = Distance.lightYears(3) + Distance.parsecs(2);
print(d);
```

```text
2.0 pc 3.0 ly
```

A `Distance` keeps each scale as its own component — useful when the input naturally arrives in mixed units.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
