# Example

This example demonstrates consumption of `dart_company_lints` through `analysis_options.yaml`. There is no runnable Dart entrypoint because the package ships analysis configuration rather than a runtime library.

## Files

- `analysis_options.yaml` includes `package:dart_company_lints/company.yaml`.
- `pubspec.yaml` declares the example-local dev dependency.

## Run

From this `example` directory:

```sh
dart pub get
dart analyze
```

The analyzer resolving the include is the smoke check for this configuration-only package.
