<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.png">
    <img src="docs/images/banner-light.png" width="820" alt="Firebase Authentication: An Android/Kotlin email-and-password authentication flow backed by Firebase Authentication.">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-3ddc84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Kotlin-7f52ff?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Firebase-6e7681?logo=firebase&logoColor=white" alt="Firebase">
</p>

<p align="center">
  <a href="#see-it-in-action">See it in action</a> ·
  <a href="#main-features">Features</a> ·
  <a href="#build-and-run">Build and run</a>
</p>

An Android/Kotlin email-and-password authentication flow backed by Firebase Authentication.

## See it in action

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/login.png" width="240" alt="Login: Email, password and a link to make an account."></td>
    <td align="center" width="50%"><img src="docs/screenshots/register.png" width="240" alt="Register: The sign-up screen, with a button back to the login."></td>
  </tr>
  <tr>
    <td align="center"><b>Login.</b> Email, password and a link to make an account.</td>
    <td align="center"><b>Register.</b> The sign-up screen, with a button back to the login.</td>
  </tr>
</table>

<details>
<summary><b>About these pictures</b></summary>

- The pictures come from the real app, running on an Android emulator.
- These builds use the placeholder Firebase settings, so the pictures show the screens only. Signing in and live data need your own Firebase project.

</details>

## Main features

- Registers a new user with an email address and password.
- Signs in an existing user.
- Opens a simple home screen after successful login.
- Provides navigation between the login and registration screens.

The home screen is currently empty, so this repository focuses on the authentication flow rather than post-login features.

## Build and run

### Firebase setup

The original Firebase configuration was excluded because it contained a project API key. Register an Android app in Firebase with package name `com.world.signup_firebase`, enable Email/Password Authentication, download `google-services.json`, and place it in `app/`.

`app/google-services.example.json` is a non-secret structural example only.

### Run and test

After adding your Firebase configuration, open the project in Android Studio and run the `app` configuration.

```bash
./gradlew test
```

On Windows, use `gradlew.bat test`. The sanitized source was verified successfully using a non-secret placeholder configuration.

<details>
<summary><b>Technical notes</b></summary>

### Technology

- Kotlin and Android Views
- View Binding
- Firebase Authentication
- Android Gradle Plugin 8.8.2
- Minimum Android SDK 28; compile/target SDK 35

</details>
