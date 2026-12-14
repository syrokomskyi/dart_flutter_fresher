# Dart & Flutter Projects - Fresher

Maintenance of _my_ Dart and Flutter open source projects.

You can freely use this project as a template to maintain your awesome projects with [Fresher](https://github.com/syrokomskyi/fresher).

## Run

All maintained projects must be placed in the same folder as `fresher`.

```sh
cls | dart ../fresher/bin/fresher.dart .
```

or

```sh
cls | dart ../fresher/bin/fresher.dart --no-upgrade .
```

## Before publishing a package

Regenerate the package through fresher and commit any resulting diff before running `dart pub publish`. Generation is idempotent, so an empty `git status` after the run means the published documentation matches the templates exactly:

```sh
dart ../fresher/bin/fresher.dart --projects <project_id> --no-upgrade --no-git-logs .
git -C ../<project_id> status --porcelain
```

If the status is not empty, review and commit the regenerated files, then publish. Never hand-edit generated files to silence the diff — change the templates here and re-run fresher instead.
