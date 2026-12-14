## Capability map

Fresher is a command-line tool with a small library core. The CLI is the primary surface.

| Element | Kind | Description |
| --- | --- | --- |
| `--projects` | option | Comma-separated project IDs to maintain; empty means all known projects. |
| `--no-changes` | flag | Dry run: report what would change without writing destination files. |
| `--no-upgrade` | flag | Skip the dependency-upgrade step. |
| `--no-git-logs` | flag | Skip fetching git logs of maintained projects. |
| `--leave-spaces` | flag | Preserve trailing spaces instead of trimming them. |
| `+` folder | concept | Files and folders copied into every maintained project. |
| `+NAME` folder | concept | Partials substituting into the placeholders of file `NAME`. |
| `+.yaml` file | concept | Variables and file-conflict resolutions per tier. |
| `doNotOverwrite` | resolution | A present file is kept; a missing one is added. |
| `overwrite` | resolution | A file is always replaced — the default. |
| `Tool` | class | Library entry point for embedding fresher in other programs. |
