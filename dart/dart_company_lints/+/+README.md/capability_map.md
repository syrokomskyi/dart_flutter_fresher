## Capability map

`dart_company_lints` ships one YAML configuration file, `lib/company.yaml`. It has no Dart runtime library and no executable API.

| Member | Kind | Description |
| --- | --- | --- |
| `package:dart_company_lints/company.yaml` | analysis-options include | The complete public surface of the package. |
| `package:lints/recommended.yaml` | upstream include | The base rule set extended by this package. |
| `strict-casts` / `strict-inference` / `strict-raw-types` | analyzer language modes | Require explicit, statically known types in the analyzed project. |
| `exclude: [build/**, lib/**.g.dart]` | analyzer exclusions | Excludes build output and generated `.g.dart` files. |
| `avoid_dynamic_calls`, `avoid_final_parameters`, `avoid_print` | lint rules | Additional restrictions beyond the recommended Dart set. |
| `prefer_const_*`, `prefer_relative_imports`, `sort_constructors_first` | lint rules | Style and consistency rules selected for company projects. |
| `omit_local_variable_types`, `use_super_parameters`, `unnecessary_*` | lint rules | Concise modern Dart style rules. |

The authoritative rule inventory is the small YAML file itself: read `lib/company.yaml` before depending on it.
