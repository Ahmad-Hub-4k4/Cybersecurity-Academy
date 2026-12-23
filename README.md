# Cybersecurity Academy (Android)

An offline Android app for planning and tracking a 26-week, self-paced cybersecurity study plan.

This is my first AI-generated app: the code was produced with Google AI Studio.

## Problem it solves

Self-study is easy to start and hard to keep going. This app keeps the plan, daily tasks, study time, notes and progress in one place, and works without an internet connection or a cloud account.

## Features

| Area | What it does |
|---|---|
| Roadmap | 182 daily lessons across 26 weeks and 7 phases, each with objectives, commands and quiz questions |
| Daily tasks | Task checklist with notes and completion tracking |
| Study timer | 90, 45 and 25 minute sessions plus breaks; time counts only when a session is saved |
| Attendance | Daily check-in with editable history |
| Learning summary | Daily reflection, self-rating and flashcards |
| Library | Projects, searchable notes and learning resources |
| Progress | Completion, streak and study-time statistics |
| Backup | JSON export and import (merge or replace) with undo, CSV export and a Markdown weekly report |
| Local accounts | Sign-up and login stored on the device, passwords hashed with salted PBKDF2-HMAC-SHA256 |

## Technology

- Kotlin and Jetpack Compose (Material 3)
- Room (SQLite) for local storage
- Kotlin coroutines and a ViewModel for state
- Moshi for JSON backup
- JUnit and Robolectric for tests

## Project structure

```text
app/src/main/java/com/example/
  data/         Room entities, DAO, repository, password hashing, curriculum
  viewmodel/    AcademyViewModel (UI state and actions)
  ui/screens/   Dashboard, Roadmap, Timer, Attendance, Tasks, Library, Progress
  ui/theme/     Colours, typography, theme
app/src/test/   Unit and Robolectric tests
```

## Run it

You need a recent Android Studio with Android SDK 36. The app supports Android 7.0 (API 24) and newer.

1. Clone the repository:

   ```bash
   git clone https://github.com/Ahmad-Hub-4k4/Cybersecurity-Academy.git
   cd Cybersecurity-Academy
   ```

2. Create the debug signing key. The build expects it in the project root, and it is not committed:

   ```bash
   keytool -genkeypair -keystore debug.keystore -storepass android -keypass android -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
   ```

3. Open the folder in Android Studio, let Gradle sync, then run the `app` configuration on an emulator or phone.

The project was built in Google AI Studio. These local steps come from the build files and have not been tested on a clean machine yet.

## Known limitations

- Data stays on one device. There is no cloud sync.
- Much of the lesson text is generated from templates and needs more hand-written detail.
- The package name is still the default `com.example`.
- The Gradle wrapper scripts (`gradlew`) are not included, so use Android Studio to build.

## Future improvements

- Add the Gradle wrapper and an automated build check
- Replace template lessons with detailed labs
- Add screenshots
