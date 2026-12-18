# GigTask

GigTask is a Flutter task manager for gig workers. It uses Firebase
Authentication for accounts and Cloud Firestore for per-user task storage.

## Features

- Email/password registration and sign-in, sign-out, and auth-state restoration
- Protected task routes
- Dashboard statistics for total, pending, completed, and overdue tasks
- Create, view, edit, delete, and complete tasks
- Filter tasks by priority and completion status together
- Sort matching tasks by due date
- Responsive Material 3 interface with light and dark themes
- Loading, empty, and error states

All task operations are scoped to the signed-in user's Firebase UID. No demo
tasks or hardcoded users are used.

## Technology

- Flutter and Dart
- Material 3
- Firebase Core, Firebase Authentication, and Cloud Firestore (FlutterFire)
- `flutter_bloc` and Equatable for state management
- GoRouter for navigation and protected routes
- `intl` for task date formatting
- Cupertino icon font assets for platform-style icons

The dependency constraints are maintained in `pubspec.yaml`; `pubspec.lock`
records resolved versions. The project was validated with Flutter 3.41.6 and
Dart 3.11.4.

## Architecture

The code is organized by feature and follows Clean Architecture:

- **Presentation** — screens, reusable feature widgets, and BLoCs.
- **Domain** — entities, repository contracts, failures, services, and use
  cases. This layer does not depend on Firebase.
- **Data** — Firebase data sources, serialization models, repository
  implementations, and error mapping.

Application-wide composition, routing, and theme state live in `lib/app`.
Shared themes and Firebase startup utilities live in `lib/core`; reusable
widgets live in `lib/shared`.

```text
lib/
  app/                 App composition, routing, app-level theme state
  core/                Firebase initialization and shared theme definitions
  features/
    auth/
      data/            Firebase Auth data source and repository
      domain/          Auth entity, contract, failures, and use cases
      presentation/    Auth BLoC, login, and registration screens
    tasks/
      data/            Firestore data source, model, and repository
      domain/          Task entity, contract, query service, and use cases
      presentation/    Task BLoC, dashboard, forms, and details
  shared/              Reusable application widgets
test/                  Unit and widget tests, with shared test fakes
```

## Firebase configuration

FlutterFire configuration is present for the `gig-task-app` project:

- `lib/firebase_options.dart` contains the generated client options.
- `android/app/google-services.json` configures the Android client.
- `firebase.json` points to the Firestore rules file.
- `lib/main.dart` initializes Firebase before `runApp` and shows an error
  screen if initialization fails.

The generated options cover Android, iOS, and Web. Windows, macOS, and Linux
Firebase options are not configured.

Before using authentication, enable **Email/Password** in Firebase Console
under **Authentication → Sign-in method**. Create a Firestore database if one
does not already exist. For local Web runs, ensure the hostname is listed under
**Authentication → Settings → Authorized domains**.

If configuring a different Firebase project:

```powershell
dart pub global activate flutterfire_cli
flutterfire configure --project=YOUR_PROJECT_ID --platforms=android,web
```

Review the generated platform files before using them. Never add a Firebase
service-account private key or other server credentials to the Flutter client.

### Firestore data structure

Tasks are stored at:

```text
users/{uid}/tasks/{taskId}
```

The Firestore document ID is the task ID; `id` is not duplicated as a document
field.

| Field | Firestore type | Meaning |
| --- | --- | --- |
| `title` | String | Task title |
| `description` | String | Task description |
| `dueDate` | Timestamp | Due date |
| `priority` | String | `low`, `medium`, or `high` |
| `isCompleted` | Boolean | Completion status |
| `createdAt` | Timestamp | Creation time |
| `updatedAt` | Timestamp | Last update time |

### Firestore security rules

The rules are maintained in `firestore.rules`. They require a signed-in user
whose UID matches the user path and deny access to all other documents:

```text
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, create, update, delete:
        if request.auth != null && request.auth.uid == userId;
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

Deploy these rules to the intended Firebase project (requires Firebase CLI
authentication and project permissions):

```powershell
firebase deploy --only firestore:rules --project gig-task-app
```

The rules file is present in the project; deployment to Firebase has not been
verified as part of this submission preparation.

## Run the application

Install dependencies:

```powershell
flutter pub get
```

Run on Web:

```powershell
flutter run -d chrome
```

Run on Android after installing Android Studio and the Android SDK:

```powershell
flutter doctor --android-licenses
flutter run -d android
```

## Build Android APK

Install/configure the Android SDK, accept its licenses, then run:

```powershell
flutter build apk --release
```

The expected output is `build\app\outputs\flutter-apk\app-release.apk`. This
APK has not been built in the current environment because the Android SDK is
unavailable.

## Tests and checks

Run the project checks with:

```powershell
dart format .
flutter analyze
flutter test
```

The recorded Phase 11 results were: `flutter pub get` succeeded, formatting
completed, analysis reported no issues, and all 42 tests passed. The Web build
also succeeded and the app entry point was launched in Chrome. Tests use fakes
for Firebase-backed behavior; live registration, account persistence across a
restart, Firestore CRUD, and deployed rules enforcement still require manual
Firebase verification.

## Screenshots

No screenshots are currently included. Before submission, add real captures
from a configured Firebase test account, for example:

- `screenshots/login.png`
- `screenshots/registration.png`
- `screenshots/dashboard.png`
- `screenshots/task-form.png`
- `screenshots/task-details.png`

Do not use fabricated task data in submission screenshots.

## Submission checklist

- [x] Source, unit tests, and responsive widget tests
- [x] Firebase client configuration and per-user Firestore rules file
- [x] Formatting, analyzer, and automated test checks
- [x] Web build and Chrome launch
- [ ] Enable Firebase Email/Password and create/verify the Firestore database
- [ ] Deploy and verify `firestore.rules`
- [ ] Manually verify live Firebase auth, persistence, task CRUD, and user isolation
- [ ] Add screenshots from the configured app
- [ ] Install Android SDK and produce the release APK
