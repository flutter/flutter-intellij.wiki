## From IntelliJ:
- update the version in `gradle.properties` and `resources/META-INF/plugin.xml`
- commit these changes
- from the menu, choose Build > Prepare plugin module for deployment
- the plugin file created as `flutter-intellij.jar` in the project root

## From github:
- go to https://github.com/flutter/flutter-intellij/releases
- select `Draft a new release`
- enter a version tag and release title of `x.y.z` (e.g., `0.0.1`)

## From https://plugins.jetbrains.com:
- sign into https://plugins.jetbrains.com
- select `'upload plugin'`
- upload the `flutter-intellij.jar` created from the earlier step

`- fini -`
