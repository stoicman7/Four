# Four — Connect Four floating coach

A small, offline Android assistant that analyses a Connect Four position and displays its recommendation in a movable floating panel above another app.

## Android compatibility

- Android 8.0 (API 26) and newer.
- Native Java app; Java 8 language compatibility.
- No account, network permission, analytics, or server.
- Uses Android's overlay permission and a foreground notification while the coach is visible.

## How to use it

1. Install the debug APK from the latest successful **Build Four APK** workflow run.
2. Open Four and choose **YOU PLAY FIRST** or **YOU PLAY SECOND** before recording any moves.
3. Tap **START FLOATING COACH** and allow **Display over other apps** when Android asks.
4. Return to your Connect Four game. Drag the floating panel by its header if it covers part of the game.
5. After each disc is dropped (yours or your opponent's), tap that move's column number (1–7) in Four's floating panel.
6. When it is your turn, the panel shows the recommended column. It recalculates after every recorded move.

Use **UNDO** if you record the wrong column. Start a new game in the main app if the move history gets out of sync.

## Important limitation — board input

The app does **not** claim to recognise arbitrary game screenshots or read the game automatically. Game boards use different themes, layouts, animations, and screen sizes; automatic recognition could silently misread a disc and recommend a move for the wrong position. This version uses explicit column entry, so the tracked board remains auditable. Every move must be recorded in order. If a move is missed or entered incorrectly, undo it or reset the match before trusting another recommendation.

## How the recommendation works

The engine checks for an immediate win and a single forced block first, then uses iterative-deepening negamax with alpha-beta pruning, move ordering, a transposition table, and a Connect Four heuristic. It is local and bounded to protect older phones. The panel reports the completed search depth / reason. It does **not** claim a mathematical solution for every possible position: in complex positions the suggestion is the best move found within the search budget, not a guarantee of a win.

The solver's unit tests cover immediate wins, immediate blocks, the opening move, finished games, and legal output.

## Downloading the APK

Open the repository's **Actions** tab, select the latest successful **Build Four APK** run, and download the `four-debug-apk` artifact. The same run also publishes a `four-source-code` artifact containing the unpacked Android project. Artifacts are temporary (the workflow retains them for 30 days), so save the APK locally after downloading.

This is a debug APK for personal installation/testing, not a Play Store release.

## Building locally

Use JDK 17, Android SDK platform 35, Android Build Tools 35.0.0, and Gradle 8.9. From the Android project directory:

```sh
gradle --no-daemon testDebugUnitTest assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.
