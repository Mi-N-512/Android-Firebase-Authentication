# Android Firebase Authentication

An Android/Kotlin email-and-password authentication flow backed by Firebase Authentication.

## What it does

- Registers a new user with an email address and password.
- Signs in an existing user.
- Opens a simple home screen after successful login.
- Provides navigation between the login and registration screens.

The home screen is currently empty, so this repository focuses on the authentication flow rather than post-login features.

## Technology

- Kotlin and Android Views
- View Binding
- Firebase Authentication
- Android Gradle Plugin 8.8.2
- Minimum Android SDK 28; compile/target SDK 35

## Firebase setup

The original Firebase configuration was excluded because it contained a project API key. Register an Android app in Firebase with package name `com.world.signup_firebase`, enable Email/Password Authentication, download `google-services.json`, and place it in `app/`.

`app/google-services.example.json` is a non-secret structural example only.

## Run and test

After adding your Firebase configuration, open the project in Android Studio and run the `app` configuration.

```bash
./gradlew test
```

On Windows, use `gradlew.bat test`. The sanitized source was verified successfully using a non-secret placeholder configuration.
