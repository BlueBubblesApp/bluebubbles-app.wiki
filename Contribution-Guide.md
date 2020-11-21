# Contribution

We encourage all contributions to this project! All we ask are you follow these simple rules when contributing:

* Write clean code
* Comment your code
* Follow [dart doc guidelines](https://dart.dev/guides/language/effective-dart)

## Pre-requisites

Please make sure you have completed the following pre-requisites:

* Install Git: [download](https://git-scm.com/downloads)
* Install the Dart SDK: [guide/download](https://dart.dev/get-dart)
* Install Flutter: [guide/download](https://flutter.dev/docs/get-started/install)
* Install a code editor. Here are a few recommended editors:
    - [Visual Studio Code](https://code.visualstudio.com/download)
    - [Android Studio](https://developer.android.com/studio)
    - [Atom](https://atom.io/)

## Building your own Flutter Engine (Optional)

One feature that is not yet native in the Dart/Flutter languages is the ability to use a keyboard to send an image to an app. For example, the ability to use the GIF keyboard in Google's Keyboard to send a GIF. There is currently an open GitHub issue for the Flutter team to implement this feature. However, as of writing this, it is not supported. You can follow the progress of the feature here:

[GitHub Issue - Image keyboard support](https://github.com/flutter/flutter/issues/20796)

That said, we have modified the Flutter engine and Flutter framework to support GIF insertion from a keyboard. We have forked the Flutter engine repository, and the flutter framework repository to integrate this feature for BlueBubbles. You can view the forked repositories here:

* [Flutter Engine](https://github.com/BlueBubblesApp/engine)
* [Flutter Framework](https://github.com/BlueBubblesApp/flutter)

If you would like to get this feature in your own personal builds, you will need to compile your own Flutter engine, which can take a few hours to complete. You can find a guide on how to setup a Flutter development environment here:

[Setting up the Engine development environment](https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment)

Make sure to use the Engine repository listed above when cloning from Git (using `gclient sync`)



