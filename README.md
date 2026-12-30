# Android Basketball Scorer

Android app for keeping score in a two-team basketball game.

## Features

- Add 1, 2 or 3 points for either team
- Remove a point to correct a mistake
- Reset both scores
- Start, stop and reset controls for a game timer

## Tech stack

Java, Android XML layouts and Gradle

## Getting started

1. Clone the repository and open the folder in Android Studio.
2. Let Gradle sync, and install Android SDK 26 if prompted.
3. Run the `app` configuration on an emulator or device with Android 4.4 (API 19) or later.

The project uses 2018-era Gradle settings and support libraries, so recent versions of Android Studio may ask you to upgrade them.

## Known issues

- The timer does not count up. `Timer()` in `MainActivity.java` runs only once and needs to schedule itself again every second.
- Scores are lost when the screen rotates, because only the timer values are saved.
