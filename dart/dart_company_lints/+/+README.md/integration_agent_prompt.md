Add the deprecated Dart package `dart_company_lints` to an existing project only when that project intentionally needs this exact legacy rule set.

Inspect `lib/company.yaml` in the installed package before changing analysis configuration. Preserve existing project-specific analyzer settings and lint rules where possible, document the deprecation in the change, and do not use this integration for a new project. Run static analysis and report the package version, changed files, diagnostics introduced by the stricter rule set, and verification results.
