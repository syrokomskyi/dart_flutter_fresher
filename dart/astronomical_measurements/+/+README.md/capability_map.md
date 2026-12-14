## Capability map

One `Unit` type combines a `double` value with a `UnitType`; conversions walk exact ratios between adjacent scales. `Distance` keeps a compound multi-scale value.

| Member | Kind | Description |
| --- | --- | --- |
| `Unit` | class | Immutable value-type pair. Equality compares value and type exactly. |
| `Unit.gigaparsec` … `Unit.millimetre` | factories | Construct a distance in a supported scale. |
| `toGigaparsec` … `toMillimetre` | getters | Convert to another scale through exact chained ratios. |
| `convertTo` | method | The general conversion behind the getters. |
| `+`, `-` | operators | Add or subtract another `Unit` — auto-converted to the left scale — or a plain number. |
| `round` / `floor` / `ceil` family | methods | Rounding in the current scale; `equalsDigits` controls default decimal places. |
| `nepper` | method | Ratio of this value to another unit converted into the same scale. |
| `Distance` | class | Compound distance keeping several scales at once, with `+`, `-`, and negation; zero components drop out. |
| `UnitType` | enum | Every supported scale with its symbol and ratio to the next larger one. |

Supported constructible scales, largest to smallest: gigaparsec, megaparsec, kiloparsec, parsec, light year, astronomical unit, kilometre, metre, centimetre, millimetre. The enum carries additional intermediate scales (million, thousand, and hundred astronomical units and kilometres) that conversions chain through.
