## Capability map

| Member | Kind | Description |
| --- | --- | --- |
| `DomainPrice` | class | Binds a full domain name to a price table and estimates its registration price. |
| `endingPriceEuro` | getter | Price in euro for the domain's ending, or `-1` when the ending is missing from the table. |
| `endingsPriceEuro` | constant map | The bundled per-ending euro prices, covering top-level and some second-level endings. |
| `DomainPrice` constructor parameter `endingsPriceEuro` | parameter | Injects a custom price table, replacing the bundled one. |
