The positional argument is the base-project path, and maintained projects resolve as its siblings — a fleet that lives in one parent folder. There is no per-project configuration inside the maintained projects themselves; the base knows them by folder name.

A run that upgrades dependencies shells out to `pub` and mutates `pubspec.lock`; `--no-changes` still deletes lock files as part of its dependency analysis. Treat lock files as regenerated artifacts on maintenance runs.

Fresher projects any file structure, not only Dart ones — the tier mechanics apply to any text-file fleet, though the dependency-upgrade step is Dart-specific.
