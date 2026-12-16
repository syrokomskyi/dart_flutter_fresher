CI runs on Flutter stable across Ubuntu, macOS, and Windows. The workflow checks formatting, runs static analysis, and executes unit tests. When the package ships agent skills under `skills/`, the workflow also validates them with `skills_lint`.

The workflow does not run Android, iOS, or web runtime tests; does not measure coverage; and does not test the lower Dart SDK bound or a minimum Flutter version.

See [Flutter CI](https://github.com/{{owner_id}}/{{project_id}}/actions/workflows/{{workflow_file_name}}) and the [test suite](https://github.com/{{owner_id}}/{{project_id}}/tree/{{default_branch}}/test).
