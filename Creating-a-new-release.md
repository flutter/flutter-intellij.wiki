## From IntelliJ:
- update the version in `gradle.properties` and `resources/META-INF/plugin.xml`
- commit these changes
- from the menu, choose Build > Prepare plugin module for deployment
- the plugin file created as `flutter-intellij.jar` in the project root

## From github:
- go to https://github.com/flutter/flutter-intellij/releases
- select `Draft a new release`
- enter a version tag and release title of `x.y.z` (e.g., `0.0.1`)
- select a binary to add to the release, choose the `flutter-intellij.jar` binary built from IntelliJ
- go to [docs/alpha/updatePlugins.xml](https://github.com/flutter/flutter-intellij/blob/master/docs/alpha/updatePlugins.xml)
- edit the file (in the github in-line editor) to reference the new release version (two places in the file to edit)

`- fini -`
