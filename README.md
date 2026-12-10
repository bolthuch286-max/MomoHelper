# Momo Helper (starter project)

A simple Android app for tracking mobile money spending. Everything is stored on the phone; nothing is uploaded.

## What works now
- Add transactions by hand (spent or received, amount, fee, category, note)
- Monthly dashboard: received, spent, fees paid, net
- "Where your money went" category breakdown
- Transaction list with delete
- Data saved in a local database (Room), so it survives closing the app

## How to run it
1. Install Android Studio (free): https://developer.android.com/studio
2. Unzip this project, then in Android Studio choose File > Open and select the `MomoHelper` folder.
3. Wait for "Gradle sync" to finish (first time needs internet and a few minutes).
   - If Android Studio offers to create or update the Gradle wrapper, accept.
4. Press the green Run button, using an emulator (Device Manager) or your own phone with USB debugging on.

## Project layout
- `app/src/main/java/com/example/momohelper/MainActivity.kt`  the screens (Jetpack Compose)
- `app/src/main/java/com/example/momohelper/MainViewModel.kt`  connects screens to data
- `app/src/main/java/com/example/momohelper/data/`  database: `Transaction`, `TransactionDao`, `AppDatabase`
- `app/build.gradle.kts`  libraries and app settings

## Next steps (suggested order)
1. Edit transactions (tap a row to change it)
2. Month picker, so you can see past months
3. Budgets per category with an 80% warning
4. Read MoMo confirmation messages (notification access or pasted text) and fill the form automatically
5. Export a monthly statement (CSV or PDF)

## Notes
- Currency is UGX, stored as whole numbers.
- Never ask users for a mobile money PIN. This app doesn't, and shouldn't.
