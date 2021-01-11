## Overview
This app is open-source and contributions are welcome!  This app is developed in Java using Android Studio and the source code lives here on GitHub, and is versioned using Git.

If you're new to app development, Git, GitHub, or Android Studio, there are plenty of tutorials and documents online to help you get started! For complete beginners, here's what these words mean:
| Tool | Description |
|------|-------------|
| Java | Programming language used to define the *logic* of the app (i.e. how the app looks, feels, and behaves)|
| Android Studio | Program that helps make writing, testing, and building the app easier. This type of program is called an "IDE" (Integrated Development Environment), and is much easier than write program files and folders using simple text editors.
| GitHub | This website which which provides the app code, tracks issues, and capture documentation like this one. Anyone can submit changes to the app code on this platform by making the change in their private code area and then requesting the change be "merged" into the code by making a "pull request".|
| Git | This is a tool that keeps track of changes to the app code over time. This type of tool is called a "VCS" (Version Control System), and makes it easy to keep track of what changed, when, and makes reviewing and recovery simple. The code lives in a Git "repo", which is a directory containing all of the code|

## Accessing and building the app
To make changes to the app or simply to build and run the app from the source code, following the steps below.
1. "Fork" the repo if you plan to contribute changes
   - "Forking" the app makes a copy of the repo under your GitHub account, where you can make any changes you need
     - See [Forking a GitHub repo](https://guides.github.com/activities/forking/) for more info
2. Download and install Android Studio
   - [Download link here](https://developer.android.com/studio)
3. Import the project into Android Studio
   - [See this blog post for detailed steps](https://getstream.io/blog/use-github-android-studio/)
4. Build and run the app
   - [See these steps to build and run](https://developer.android.com/studio/run)
   - Make sure the "Android Debug" build variant is selected when running
   - You can either run on the Android Emulator (software program) or plug in a device and build and run on that device.
     - [See here for steps to run on the emulator](https://developer.android.com/studio/run/emulator)
     - [See here for steps to run on a real device](https://developer.android.com/studio/run/device)

## Contributing changes to the app
To contribute changes to the app:
1. Make the change in your local repo on your computer
2. "Commit" and "Push" the updates to your forked repo on GitHub
3. Make a "Pull Request", to request the changes be reviewed for inclusion
   - [See here for more info](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)

## Adding a new type of coin
To add a new type of coin to the app, following the steps below:
1. Create the new coin class
   - Create a new class file in [src/main/java/com/spencerpages/collections/](https://github.com/anwilli5/coin-collection-android-US/tree/master/app/src/main/java/com/spencerpages/collections)
   - The new class should extend `CollectionInfo`, and implement all required methods
   - See other coin classes for examples
   - Make sure to update info such as start date, end date, mints, and years
2. Add the new class to the `COLLECTION_TYPES` list in [MainApplication.java](https://github.com/anwilli5/coin-collection-android-US/blob/master/app/src/main/java/com/spencerpages/MainApplication.java)
3. Add a unit test to ensure the correct number of coins are generated
   - Add the test to [CollectionCreationTests.java](https://github.com/anwilli5/coin-collection-android-US/blob/master/app/src/test/java/CollectionCreationTests.java)

## Unit testing
We've created "unit tests" for the app, which tests small pieces of the app to ensure they work properly. These tests can be run via the command line, using the following command:
```
cd path/to/cloned/repo
./gradlew testAndroidDebugUnitTest
```
[See these steps for command-line setup](https://developer.android.com/studio/build/building-cmdline)

## Running lint
Running "lint" performs static code analysis to detect possible issues.  To run lint, run the commands below:
```
cd path/to/cloned/repo
./gradlew lint
```
[See these steps for command-line setup](https://developer.android.com/studio/build/building-cmdline)

## Helpful Links
- [Coding Standard](https://source.android.com/source/code-style.html)
- [Commit Message Format](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)

## Publishing to Google Play Store
[Follow these steps](https://developer.android.com/distribute/best-practices/launch/launch-checklist)

## Publishing to Amazon App Store
1. [Test app by uploading here](https://developer.amazon.com/app-testing-service)
2. [Submit the new app version](https://developer.amazon.com/docs/app-submission/submitting-apps-to-amazon-appstore.html)
Follow these steps:
3. [Follow these steps to update an existing app](https://developer.amazon.com/docs/app-submission/update-published-app.html)

The "AndroidRelease" build variant is for release to the Android App Store and "AmazonRelease" build variant is for release to the Kindle App Store.