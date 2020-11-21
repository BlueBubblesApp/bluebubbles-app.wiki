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

Once you have a code editor installed, remember to install all of the required plugins/extensions such as the following:

* Dart
* Flutter

## Building your own Flutter Engine (Optional)

One feature that is not yet native in the Dart/Flutter languages is the ability to use a keyboard to send an image to an app. For example, the ability to use the GIF keyboard in Google's Keyboard to send a GIF. There is currently an open GitHub issue for the Flutter team to implement this feature. However, as of writing this, it is not supported. You can follow the progress of the feature here:

[GitHub Issue - Image keyboard support](https://github.com/flutter/flutter/issues/20796)

That said, we have modified the Flutter engine and Flutter framework to support GIF insertion from a keyboard. We have forked the Flutter engine repository, and the flutter framework repository to integrate this feature for BlueBubbles. You can view the forked repositories here:

* [Flutter Engine](https://github.com/BlueBubblesApp/engine)
* [Flutter Framework](https://github.com/BlueBubblesApp/flutter)

If you would like to get this feature in your own personal builds, you will need to compile your own Flutter engine, which can take a few hours to complete. You can find a guide on how to setup a Flutter development environment here:

[Setting up the Engine development environment](https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment)

Make sure to use the Engine repository listed above when cloning from Git (using `gclient sync`)

## Forking the Repository

In order to start contributing, follow these steps:

1. Create a GitHub account
2. Fork the `BlueBubbles-Android-App` repository: [here](https://github.com/BlueBubblesApp/BlueBubbles-Android-App)
3. On your desktop, clone your forked repository:
    * HTTPS: `git clone https://github.com/BlueBubblesApp/BlueBubbles-Android-App.git`
    * SSH: `git clone git@github.com:BlueBubblesApp/BlueBubbles-Android-App.git`
4. Set the upstream to our main repo (this will allow you to pull official changes)
    * `git remote add upstream git@github.com:BlueBubblesApp/BlueBubbles-Android-App.git`
5. Fetch all the required branches/code
    * `git fetch`
    * `git fetch upstream`
6. Pull the latest changes, or a specific branch you want to start from
    * Pull code from the main repository's master branch: `git pull upstream master`
    * Checkout a specific branch: `git checkout upstream <name of branch>`

## Committing Code

1. Make your code changes :)
2. Create your own branch
    * `git checkout -b <your name>/<feature>`
    * Example: `git checkout -b zach/improved-animations`
3. Stage your changes to the commit using a code-editor plugin, or Git directly
    * Stage a specific file: `git add <file name>`
    * Stage all changes: `git add -A`
4. Commit your changes
    * `git commit -m "<Description of your changes>"`
5. Push your changes to your forked repository
    * `git push origin <your branch name>`

## Submitting a Pull-Request

Once you have made all your changes, follow these instructions:

1. Login to GitHub's website
2. Go to your forked `BlueBubbles-Android-App` repository
3. Go to the `Pull requests` tab
4. Create a new Pull request, merging your changes into the main `development` branch
5. Please include the following information with your pull request:
    * The problem
    * What your code solves
    * How you fixed it
6. Once submitted, your changes will be reviewed, and hopefully committed into the master branch!
