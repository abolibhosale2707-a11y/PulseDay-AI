# PulseDay AI (Android Project)

## How to Build the APK with GitHub Actions
1. Create a new repository on GitHub.
2. Unzip `PulseDayAI_Android_Project.zip` and upload all files (including `.github/workflows/build-apk.yml`) to the repository.
3. Open the **Actions** tab on GitHub.
4. Run **Build Android APK** (or let it trigger automatically on push).
5. When the run finishes, download the **PulseDayAI-debug-apk** artifact and install the `.apk` file on your Android phone.

## Included Modules
- `VoiceCommandParser.kt`: Automatic categorization for water, meals, steps, weight, sleep, and task commands.
- `AppDatabase.kt` & `Entities.kt`: Local Room SQLite storage for tasks, water, meals, fitness, sleep, and voice history.
- `ReminderScheduler.kt` & `ReminderReceiver.kt`: Daily repeating notification reminders via `AlarmManager`.
- `MainActivity.kt`: Jetpack Compose UI with microphone trigger and bottom navigation.
