# Build and deploy yourself

**Note: The following guides are tailored to the Android Studio IDE

### Pre-requisites
* Complete the [Pre-Requisites](https://github.com/BlueBubblesApp/bluebubbles-app/wiki/Contribution-Guide#pre-requisites) and [Forking the Repository](https://github.com/BlueBubblesApp/bluebubbles-app/wiki/Contribution-Guide#forking-the-repository) steps in the [Contribution Guide](https://github.com/BlueBubblesApp/bluebubbles-app/wiki/Contribution-Guide)
* You will notice under the "Dart Analysis" tab at the bottom of the window that there are some errors related to `content commit`. Click on each of these errors and comment them out using `//` at the beginning of those lines. For example, `onContentCommitted: onContentCommit,` should become `//onContentCommitted: onContentCommit,`.

## Android

**Important note: Building yourself will cause you to lose the ability to insert GIFs from your keyboard!

1. Find `android > app > build.gradle` (not to be confused with `android > build.gradle`), and scroll down to `signingConfig signingConfigs.release` (near line 75). Change this to `signingConfig signingConfigs.debug`.
2. In the same file, add `debug {}` directly underneath
```gradle
release {
  keyAlias keystoreProperties['keyAlias']
  keyPassword keystoreProperties['keyPassword']
  storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
  storePassword keystoreProperties['storePassword']
}
```
3. Now you are ready to build the app. Put your cursor back into a `.dart` file (otherwise the build option may be grayed out), and then in the top toolbar, select `build > Flutter > APK`. This will run for some time and eventually output the file. You can then transfer this file to your Android phone and install it!

## Web

1. In the terminal window at the root of the project directory, run `flutter build web --web-renderer=canvaskit`. It will output the build files to `build/web` to be hosted on your server.

## Desktop

Coming soon!