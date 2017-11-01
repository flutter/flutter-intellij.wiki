# Creating a new release 

## From IntelliJ:
- ensure that the changelog in `resources/META-INF/plugin.xml` is up-to-date (from the current milestone)
  * edit **plugin.xml.template**: update version number, release notes
  * run `ant plugin.xml` in a terminal emulator to update **plugin.xml**
- commit these changes
- in a terminal emulator, `cd /project/root; ./build-all.sh`
- the plugin files created as `flutter-intellij.jar` and `flutter-studio.zip` in /project/root/artifacts

## From github:
- go to https://github.com/flutter/flutter-intellij/releases
- select `Draft a new release`
- enter a version tag and release title of `x.y.z` (e.g., `12.0`)

## From plugins.jetbrains.com:
- sign into https://plugins.jetbrains.com

### IntelliJ
- from https://plugins.jetbrains.com/plugin/9212?pr=idea, select `'update plugin'`
- upload the `flutter-intellij.jar` created from the earlier step (note: the `.jar` file)

### Android Studio
__Note:__ `io.flutter.as` has been removed, and will need to be re-created if we decide to distribute this way.
- ~~from https://plugins.jetbrains.com/plugin/10139-flutter, select `'update plugin'`~~
- ~~upload the `flutter-intellij.zip` created from the earlier step (note: the `.zip` file)~~

# Pushing a patch to an existing release

When it's necessary to patch a previously released build:

## Create a branch

- the fix should have already been committed to master
- look at the [releases page](https://github.com/flutter/flutter-intellij/releases) and get the git commit of the release to patch
- create a new branch locally from that commit (`git branch release_15.0 4324f80`)
- change to that branch (`git checkout release_15.0`)

## Cherry-pick the fix

- cherrypick the specific commit (`git cherry-pick 2d8ac6a`)
- rev the plugin numbers (append `.1` to the plugin version in `resources/META-INF/plugin.xml`)
  - See details on editing under "Creating a new release", above
- commit your version change and push the new branch up to the repo
  -  if on a fork of the main repo, please make sure to push to the main repo: `git push upstream release_15.0`
  -  if the branch already exists on the upstream repo, use `git checkout -b release_15.0 upstream/release_15.0` to get a local copy

## Re-deploy the new Jar

- build a new version of the jar file (run build-all.sh as described above)
- sign into https://plugins.jetbrains.com
- from https://plugins.jetbrains.com/plugin/9212?pr=idea, select `'update plugin'`
- upload the `flutter-intellij.jar` created from the earlier step (note the `.jar` file)
- from https://plugins.jetbrains.com/plugin/10139-flutter, select `'update plugin'`
- upload the `flutter-intellij.zip` created from the earlier step (note: the `.zip` file)
