# Ludo Master

Kotlin · Jetpack Compose (Material 3) · MVVM · Navigation Compose · Coroutines/StateFlow · Room (KSP)

## Build the APK on GitHub
1. Create a GitHub repo and push this folder to `main` (or `master`).
2. Open **Actions → Build Ludo Master APK** (or trigger it with *Run workflow*).
3. Download the **LudoMaster-APK** artifact → `app-debug.apk`, then install it.

> `gradle/wrapper/gradle-wrapper.jar` is a binary that could not be generated offline in the
> environment this project was written in. The workflow detects a missing jar and regenerates
> the wrapper automatically (`gradle wrapper --gradle-version 8.9`), so the first push still builds.
> To commit the jar yourself: run `gradle wrapper --gradle-version 8.9` once locally
> (or open the project in Android Studio) and commit the resulting `gradle/wrapper/` files.

## Local build
`./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`

## Wi-Fi / Hotspot multiplayer
- Host (Red) taps **Open Room**, shares the room code, picks 2–4 players and Start Match.
- Guests enter the code (or the host IP; empty = Wi-Fi gateway IP), a name and a free color.
- Colors by size: 2 players = Red+Yellow, 3 = Red+Green+Yellow, 4 = all.
- TCP port 8888, newline-delimited JSON. The host is authoritative (validates turn, rolls dice, applies moves, broadcasts state).
