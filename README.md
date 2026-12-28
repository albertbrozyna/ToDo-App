# ToDo App

An Android to-do list with categories, attachments and reminders, built with Kotlin, Jetpack Compose and Room. I made it during my studies, in May and June 2025.

<p>
  <img src="docs/home.png" alt="Task list" width="220">
  <img src="docs/edit.png" alt="Editing a task" width="220">
  <img src="docs/settings.png" alt="Settings" width="220">
</p>

## Features

- **Tasks:** title, description, category, due date, completion status and attachments.
- **List:** search by title or category, sort by due date, hide completed tasks, delete all tasks after confirmation.
- **Reminders:** a notification a set number of minutes before the due date. Tapping it opens the task.
- **Attachments:** files are copied to the app's private storage, so they still open if the original is moved or deleted.
- **Settings:** your own categories, hiding of completed tasks, and the reminder lead time.

All data stays on the phone. There is no account or server.

## How it works

| Part | Approach | Code |
|---|---|---|
| Storage | Room database; settings in `SharedPreferences` | [`Data.kt`](app/src/main/java/com/example/todo/Data.kt) |
| Reminders | alarms from `AlarmManager` (exact ones when the system allows them), received by a `BroadcastReceiver` that shows the notification | [`Utils.kt`](app/src/main/java/com/example/todo/Utils.kt) |
| Attachments | copied to internal storage and opened in other apps through `FileProvider` | [`AddTask.kt`](app/src/main/java/com/example/todo/taskdetails/AddTask.kt) |
| Navigation | Navigation Compose, with a direct route from a notification to its task | [`ToDoApp.kt`](app/src/main/java/com/example/todo/mainscreen/ToDoApp.kt) |

## Known issues

- Reminders are lost after the phone restarts.
- Android 14 and newer turn exact alarms off by default. Reminders can then be a few minutes late, unless you allow "Alarms & reminders" for the app in the system settings.
- The screens read the database directly, without a `ViewModel`, and there are no tests beyond the Android Studio template.

## Running it

You need Android Studio, or JDK 17 or newer with Android SDK 35. The app runs on Android 8.0 (API 26) and newer.

Open the project in Android Studio and run the `app` configuration, or build the APK from the command line:

```bash
git clone https://github.com/albertbrozyna/ToDo-App.git
cd ToDo-App
sh gradlew assembleDebug
```

The APK is saved in `app/build/outputs/apk/debug/`.
