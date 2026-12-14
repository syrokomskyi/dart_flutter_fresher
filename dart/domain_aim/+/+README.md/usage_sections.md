The examples assume the import:

```dart
import 'package:domain_aim/domain_aim.dart';
```

### Grade one ending

```dart
final appraiser = Appraiser.personalBusinessCard();
print(appraiser.appraiseTld('com'));
```

```text
YES
```

### List the suitable endings

```dart
final appraiser = Appraiser.personalBusinessCard();
final yesEndings = appraiser.filter([Grade.YES, Grade.Yes, Grade.yes]);
print(yesEndings.keys.take(5).toList());
```

```text
[biz, black, com, contact, cool]
```

Grade relevance is `YES` > `Yes` > `yes`; the same casing scale applies to the negative grades.

### Grade a full domain

```dart
print(appraiser.appraiseDomain('myname.com.au'));
```

```text
yes
```

The longest matching ending wins, so a second-level ending such as `com.au` is graded before `au`.

### Custom suitability tables

Construct `Appraiser` directly with your own `EndingsGrade` map to appraise domains for a use case the package does not ship. The bundled table originates from the maintainer's [grading spreadsheet](https://docs.google.com/spreadsheets/d/19pdLp-b3vX9dGn3TsSvFMT5G0sdyfOhI6_Bmcdxju-I).

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
