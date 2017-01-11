The Dart specific smarts for the flutter-intellij plugin are powered by Dart's analysis server. It's a server process that provides errors and warnings as you type, code completion, refactorings, and other IDE-level features. Sometimes it goes sideways; in those cases, this series of steps can help provide us with the information necessary to debug the problem:

- in IntelliJ, open the registry (`cmd-shift-A` and search for `'Registry'`)
- search for the key `dart.additional.server.arguments`
- change the value to `--instrumentation-log-file=/path/to/log/file` (and point it to a path for your machine)
- close the dialog; a restart may be necessary

The next time IntelliJ runs, the analysis server will log diagnostic information to the given path.