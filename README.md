# Mutual Help

A Java Android prototype created during the COVID-19 pandemic to help people request and find assistance.

## Stack

- Android SDK (original compile and target SDK 30).
- Firebase Authentication and Cloud Firestore.
- Gradle wrapper and Android Studio.

## Run locally

1. Open this repository in Android Studio.
2. Install the Android SDK and a JDK compatible with the Gradle version checked into this repository.
3. Create a dedicated development Firebase project, register the Android application using its application ID from `app/build.gradle` and place the project's client configuration locally where the Google Services plugin expects it.
4. Review Firebase authentication and Firestore rules; use only isolated test data.
5. Sync Gradle and run the app on an emulator or test device.

This project is a 2021 prototype; it has not been validated against current Android toolchains or security requirements. Do not use original shared service credentials or collect real emergency-response data.
