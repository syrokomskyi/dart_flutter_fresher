The package is consumed by the analyzer, not imported by application code.

### Include the rule set

```yaml
include: package:dart_company_lints/company.yaml
```

### Add or override project rules

Analysis options are ordinary YAML. A project can add project-specific rules after the include:

```yaml
include: package:dart_company_lints/company.yaml

linter:
  rules:
    - public_member_api_docs
```

### Migrate away

Because the package is deprecated, new projects should copy the small rule list into their own `analysis_options.yaml` or depend directly on a maintained lint package such as `lints` or `flutter_lints`.
