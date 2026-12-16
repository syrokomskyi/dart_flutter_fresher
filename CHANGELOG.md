# Changelog

All notable changes to this project are documented here. Entries are grouped by type; repetitive documentation, CI, and dependency-only maintenance is summarized.

## Unreleased

### Added

- Added product-specific Fresher overlays for the remaining controlled publishable packages that were outside the documentation-standard inventory: `dart_company_lints`, `dart_tiledmap`, `uni_color_model`, `uni_color_name`, and `uni_color_palette`.
- Added product-specific license inputs for packages whose copyright attribution must not collapse into the generic license template, including the Blue Fire attribution in `dart_tiledmap`.

### Changed

- Introduced the `default_branch` template variable instead of hardcoding `master` in repository links and CI branch triggers.
- Changed generated Dart and Flutter CI format gates to format tracked Dart files rather than scanning ignored generated/build output with `dart format .`.

## 2026-12-16

### Changed

- Established this file as the unversioned maintenance log for the Fresher template hierarchy.
- The repository remains unversioned because it is a template and overlay source tree rather than a publishable Dart package; it did not receive a package version in the fleet-wide major reset.

### Docs

- The templates in this repository remain the source of truth for generated package documentation in the Dart/Flutter fleet.
- Corrected the Fresher usage example to name the current `warpgogol.com` publisher.
- Synchronized the domain package README contract details back into their product overlays so regeneration preserves the reviewed behavior documentation.
