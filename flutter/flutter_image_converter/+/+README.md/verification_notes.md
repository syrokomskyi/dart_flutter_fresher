CI on the master branch runs on Flutter stable across Ubuntu, macOS, and Windows. On each host, the workflow checks formatting, runs static analysis, executes unit tests, and validates the package skill with `skills_lint`.

The workflow does not run Android, iOS, or web runtime tests; does not measure coverage; and does not test the lower Dart SDK bound or a minimum Flutter version.

See [Flutter CI](https://github.com/syrokomskyi/flutter_image_converter/actions/workflows/flutter-ci.yml) and the [test suite](https://github.com/syrokomskyi/flutter_image_converter/tree/master/test). The live workflow runs are the evidence source; this README intentionally does not copy run timestamps or durations that can become stale.
