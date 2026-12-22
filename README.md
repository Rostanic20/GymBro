# GymBro

An Android app for following one training and nutrition program: it tells you what to lift today, what to eat, and when to change either. It needs no account and no network connection.

<p>
  <img src="docs/today.png" alt="Today: calories left, macros, meals and the day's workout" width="250">
  <img src="docs/session.png" alt="Logging sets with the rest timer running" width="250">
  <img src="docs/train.png" alt="The training program, day by day" width="250">
</p>

## Features

**Training**
- Logs sets with weight, reps and reps in reserve, and starts a rest timer after each one
- Suggests the next load by double progression: once every set reaches the top of the rep range, the weight goes up
- Recommends a deload when the top set loses reps two sessions in a row
- Works out the warm-up ramp from the working weight
- Lets you edit each day of the program and swap an exercise when the machine is taken

**Food**
- Logs meals by the gram from an editable food list, or in one tap from recipes
- Tracks calories and macros against daily targets
- Reminds you of each meal at the time you set

**Body**
- Daily weigh-ins with a 7-day average and a 12-week chart
- A weekly check that suggests 150 kcal more or less, based on the weight trend and waist measurement
- Progress photos, compared side by side

**Around the app**
- Home screen widget with calories left and the next meal
- Steps and sleep from Health Connect
- Backup to a single zip, by hand or every week to a folder you choose

## Tech

Kotlin, Jetpack Compose with Material 3, Navigation 3, Coroutines and Flow, SQLDelight, DataStore, Koin, WorkManager, Glance and Health Connect.

The training and nutrition rules (progression, deload, warm-up, weekly check) are plain Kotlin in `domain`, with no Android dependencies, and are unit tested. CI runs lint, the tests and a check of the database migrations on every pull request.

## Building

Needs Android 14 (API 34) or newer on the device. CI builds with JDK 25.

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

## License

All rights reserved. The code is published for viewing only, see [LICENSE](LICENSE).
