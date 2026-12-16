# Gem Jatra

An original, offline, portrait match-3 game by Ankush Kewda. Start the game, then swipe or tap adjacent gems to match three or more. Cascades earn bonus points. Reach the score target before your moves run out to unlock the next level. Includes ten levels, hints, restart, reshuffling when the board has no moves, distinct gem silhouettes, and locally saved high score and unlock progress.

## Install the preview

Use GemJatra-v1.0.0-test.apk on Android 6.0 (API 23) or newer. Android may ask you to approve installing from the app that opened the APK. This is a test-signed sideload build, not a Play Store release. The game declares no Android permissions and does not use a network connection.

## Build from source on Windows

Prerequisites: Java 17, Android SDK Platform 34, and Android SDK Build Tools 36.0.0 or newer with AAPT2, D8, zipalign and apksigner. Set ANDROID_SDK_ROOT and JAVA_HOME or use the automatically detected SDK/OpenJDK installed with Unity 6.7. Unity itself is not used.

    powershell -ExecutionPolicy RemoteSigned -File .\build.ps1

The script tests the pure Java engine, compiles Android resources/Java, converts classes to DEX, packages and aligns the APK, test-signs it, and verifies the signature. Art and animation are rendered by the app, with no external asset dependencies. Output: dist\GemJatra-v1.0.0-test.apk. The separate local test signing key is in .signing and must stay out of the repository. Use your own protected release key for a production version.

The app uses its own name, visual design and source code. It is not affiliated with any commercial match-3 game.