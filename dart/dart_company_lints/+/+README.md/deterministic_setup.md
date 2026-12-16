### Deterministic setup

For an existing consumer, install the package:

```sh
dart pub add dart_company_lints
```

Include the shared analysis options in `analysis_options.yaml`:

```yaml
include: package:dart_company_lints/company.yaml
```

Then run the analyzer:

```sh
dart analyze
```

For new projects, prefer copying the rules from `lib/company.yaml` or depending on a maintained lint package instead of adding a dependency on this deprecated package.
