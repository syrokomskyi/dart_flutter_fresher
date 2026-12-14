### The three tiers

A fresher base is a plain project folder sitting next to the projects it maintains:

![Root folders of a base next to any Dart project](https://raw.githubusercontent.com/syrokomskyi/fresher/master/images/screenshots/root_dart_any_base.png)

Inside the base, three tiers inherit into each other — root applies to everything, the SDK tier refines per language, and the project tier refines per package:

![Root folders for the base](https://raw.githubusercontent.com/syrokomskyi/fresher/master/images/screenshots/root_base.png)

| Tier folders | Contents |
| --- | --- |
| `+` — files copied to every project | ![Files copied from the root base](https://raw.githubusercontent.com/syrokomskyi/fresher/master/images/screenshots/files_for_add_from_root_base.png) |
| `dart` — Dart projects | ![Files copied from the Dart SDK base](https://raw.githubusercontent.com/syrokomskyi/fresher/master/images/screenshots/files_for_add_from_dart_sdk_base.png) |
| `flutter` — Flutter projects | ![Files copied from the Flutter SDK base](https://raw.githubusercontent.com/syrokomskyi/fresher/master/images/screenshots/files_for_add_from_flutter_sdk_base.png) |

A maintained project can carry its own tier inside the base — here `id_gen` adds project-specific partials:

![Files copied from the id_gen project tier](https://raw.githubusercontent.com/syrokomskyi/fresher/master/images/screenshots/files_for_add_from_id_gen_dart_sdk_base.png)

Variables and files with the same name resolve downward: the deeper tier wins.

### Variables and templating

Each tier declares variables in `+.yaml` — project identity at the project tier:

```yaml
variables:
  project_id: id_gen
  project_title: IdGen
```

SDK-wide facts at the SDK tier:

```yaml
variables:
  workflow_file_name: dart-ci.yml
```

And shared ownership plus conflict policy at the root tier:

```yaml
file_conflict_resolutions:
  - name: CHANGELOG.md
    resolution: doNotOverwrite

variables:
  owner_id: syrokomskyi
  publisher_id: syrokomskyi.com
```

Values template with [mustache syntax](https://mustache.github.io): `{{owner_id}}` inside any file or variable is substituted at projection time, variables can reference other variables, and nesting resolves to any depth.

A folder named after a file — `+README.md` next to the `README.md` template — provides partials: each file inside it is a variable whose name is the file name and whose value is the file content.

![README template with placeholder files in the root base](https://raw.githubusercontent.com/syrokomskyi/fresher/master/images/screenshots/readme_md_from_root_base.png)

### File-conflict resolution

Fresher is invisible to the projects it maintains: nothing inside them references the tool, and dropping it costs nothing. The conflict policy protects hand-edited files — with `doNotOverwrite`, an existing `CHANGELOG.md` survives every run while a missing one is created. The default resolution is `overwrite`.

### Running

```sh
# maintain everything the base knows
dart path/to/fresher/bin/fresher.dart .

# maintain selected projects only
dart path/to/fresher/bin/fresher.dart --projects id_gen,title_widget .

# dry run: report without writing
dart path/to/fresher/bin/fresher.dart --no-changes --no-upgrade .
```

The log output reports every file per project as modified, unchanged, or skipped:

![Log output — per-file status report](https://raw.githubusercontent.com/syrokomskyi/fresher/master/images/screenshots/log_1.png)

![Log output — summary tables per project](https://raw.githubusercontent.com/syrokomskyi/fresher/master/images/screenshots/log_2.png)

### How fresher compares

The maintenance-tool landscape for Dart overlaps only partially — fresher concentrates on keeping files, READMEs, and dependencies current across many independent repositories:

| Capability | Cider | Fresher | Melos | PublishTools | Sidekick |
| --- | :-: | :-: | :-: | :-: | :-: |
| Keep README up to date | — | yes | — | yes | — |
| Keep other files up to date | — | yes | — | — | — |
| Upgrade dependencies | — | yes | yes | — | — |
| Keep CHANGELOG up to date | yes | — | yes | yes | yes |
| Multirepos | yes | yes | — | yes | yes |
| Monorepos | yes | yes | yes | yes | yes |
| Analyze and format code | — | — | yes | yes | yes |
| Publish to pub.dev | — | — | yes | yes | — |
| Set versions | yes | — | yes | — | yes |

The tools compose rather than compete: a fleet can run Melos for analysis and publishing while fresher keeps documentation and shared files in projection.

Use the capability map for the complete CLI surface.
