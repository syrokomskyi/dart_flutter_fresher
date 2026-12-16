The examples assume the import:

```dart
import 'package:domain_price/domain_price.dart';
```

### Price one domain

```dart
const dp = DomainPrice('mykid.academy');
print('Price for `${dp.domain}` is ${dp.endingPriceEuro} euro.');
```

```text
Price for `mykid.academy` is 29 euro.
```

The longest matching ending wins independent of table order, so second-level endings such as `co.uk` price differently from their parent when both are in the table. Lookup follows DNS case-insensitivity and accepts one trailing root dot (`mykid.COM.` prices like `mykid.com`). Table keys are lowercase ASCII endings; internationalized names must already be punycode-encoded. An ending missing from the table prices to `-1`.

### Custom price tables

```dart
final mine = DomainPrice('mykid.academy', endingsPriceEuro: {'academy': 19});
print(mine.endingPriceEuro);
```

```text
19
```

Pass your own `endingsPriceEuro` map when you track a registrar with different pricing. The bundled table originates from the maintainer's [price spreadsheet](https://docs.google.com/spreadsheets/d/12v_r3ntwXvEAPXaWXm57Po_h8JmXnwx5vuzXeMSl7CM), compiled from public registrar price lists.

Use the capability map for the complete API surface. Generated API documentation gives member-level signatures.
