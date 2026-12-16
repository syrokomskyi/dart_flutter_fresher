The examples assume the import:

```dart
import 'package:domain_available/domain_available.dart';
```

### Check one domain

```dart
final checked = await DomainAvailable('openai.com').firstRegisteredStatus();
print('The ${checked.domain} is ${checked.registeredStatus}.');
```

```text
The openai.com is taken.
```

### Check a name across the default TLD set

```dart
final results = await DomainAvailable('myproject').registeredStatus();
for (final r in results) {
  print('${r.domain}: ${r.registeredStatus}');
}
```

### Sanitize a URL down to the domain

```dart
print('https://www.happy.com/path_to/page'.sanitizeDomain);
```

```text
happy.com
```

### Custom checkers

Implement `BaseDomainChecker` to query another source — a paid availability API, an internal registry — and pass it to the `DomainAvailable` constructor through the `checker` parameter. `RdapCheck` also accepts an injectable request transport so tests can exercise RDAP status mapping deterministically without network access.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
