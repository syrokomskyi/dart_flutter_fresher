API fingerprint:

```dart
const price = DomainPrice('mykid.academy');
final euros = price.endingPriceEuro;
final custom = DomainPrice('example.dev', endingsPriceEuro: {'dev': 12});
```
