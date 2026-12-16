CI runs on Dart stable on Ubuntu. The workflow checks formatting of tracked Dart files when present and runs static analysis.

The workflow does not run unit tests because the package ships YAML configuration rather than Dart implementation code. It does not measure coverage, test the lower Dart SDK bound, or run matrix builds across operating systems.

See [Dart CI](https://github.com/{{owner_id}}/{{project_id}}/actions/workflows/{{workflow_file_name}}).
