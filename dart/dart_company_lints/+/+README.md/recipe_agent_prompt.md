Migrate an existing Dart project from an inline copy of the company lint rules to `dart_company_lints` without changing runtime behavior.

Compare the project's current `analysis_options.yaml` with `lib/company.yaml`, preserve intentional project-specific overrides, replace duplicated rules with the package include, and record the package deprecation in the migration notes. Run formatting and static analysis, distinguish pre-existing diagnostics from newly introduced ones, and report the package version, changed files, and verification results.
