From the base project folder — the directory holding the `+` tier folders:

```sh
dart path/to/fresher/bin/fresher.dart --projects id_gen,title_widget --no-upgrade .
```

Omit `--projects` to maintain every project the base knows; add `--no-changes` for a dry run that only reports.
