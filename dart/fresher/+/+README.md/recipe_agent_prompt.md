Set up a fresher base project that maintains several Dart packages with `fresher` in a Dart command-line program.

Define root-tier variables in `+.yaml`, project README templates through `+` folders, and run a `--no-changes` dry run first. Use a scratch fleet rather than production repositories and report which files would change per project.

Inspect the installed package version and public API before changing code. Preserve existing behavior, handle relevant failures and resource ownership, and make any required project changes. Keep the implementation self-contained, add or update a minimal working example and relevant tests, then run static analysis and tests. Report the package version, changed files, and verification results.
