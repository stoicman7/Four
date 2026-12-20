# Four — Live Connect Four Coach

Four is a native Android floating assistant for the **4 en ligne / Connect Four** game in the supplied screenshots. It reads the visible 7 × 6 board, recognises the teal and pink discs, determines whose turn it is, and shows the recommended column above the game.

## Android compatibility

- Minimum Android version: **Android 8.0 (API 26)**.
- Native Java application; no WebView, account, server, analytics, or internet permission.
- Uses Android MediaProjection for local screen capture and a movable `TYPE_APPLICATION_OVERLAY` panel.
- Debug APK for personal installation/testing.

## Start a game

1. Open Four and select one of the two roles: **I PLAY FIRST** or **OPPONENT FIRST**.
2. Tap **START LIVE SCREEN COACH**.
3. Allow **Display over other apps** when Android asks.
4. Approve the Android screen-capture prompt. Four needs this permission to see the game.
5. Return to the game. Four scans the screen automatically; there is no move-entry or column-tapping step.
6. The small floating bubble shows the recommended column number when it is your turn. Tap it to expand the coach. Drag the whole small bubble, or drag the large grip at the top of the expanded panel, to move it. The panel docks to the nearest screen edge.
7. The panel says **OPPONENT'S TURN** while it waits for the next disc. It refreshes from the visible board automatically. **SCAN** is available as a manual rescan control, not a move-entry control.
8. Close the panel with **×**, use **STOP LIVE SCREEN COACH** in Four, or stop it from the foreground notification to end capture.

The starter choice is remembered. Start each new match with the correct choice so turn ownership is calculated correctly. In the supplied game, teal is the first player's colour and pink is the second player's colour.

## Screen recognition and privacy

Four uses on-device pixel analysis, not OCR or an online vision service. It searches for the game's wooden board and its seven columns × six rows of dark wells, classifies the teal/pink discs, checks gravity and move order, and verifies that no move occurred after a win. The solver receives a position only after these checks pass. When the board is hidden, partly covered, animating, or not recognised confidently, the panel reports that it cannot find the board rather than inventing a move.

The reader was tested locally against both supplied screenshots: the six-disc position and the one-disc position. It also recognises the screenshots after another downscale and rejects a blank screen. Unit tests cover empty and populated boards, turn ownership, repeated moves in one column, impossible floating discs, and games with moves after a win.

Recognition is tuned to the **specific wood / dark-hole / teal / pink board style** in the supplied screenshots. It is not claimed to recognise every Connect Four app, theme, device orientation, colour palette, or layout. The app has not yet been physically tested on the user's handset, so verify the first live reading before relying on a recommendation.

Captured frames are processed in memory only. Four does not save screenshots, record video, transmit screen content, or request internet access. Android's screen-capture permission remains active only for the live session; stop the coach to end it.

## Move analysis

The local solver checks immediate wins and single-column forced blocks first, then uses iterative-deepening negamax, alpha-beta pruning, centre-first move ordering, and a transposition table with a bounded search budget. The expanded panel reports the reason or search depth. Tactical wins and blocks are checked directly; other moves are the strongest continuation found within the available local search budget, not a guarantee that every position is mathematically solved.

## Build and download

The GitHub Actions workflow reconstructs the source archive, runs the solver, screen-reader, and turn-logic unit tests, builds the APK with JDK 17, Gradle 8.9, and Android SDK Platform 35, and publishes two artifacts:

- `four-debug-apk` — installable debug APK.
- `four-source-code` — complete Android project source ZIP.

Open **Actions → Build Four APK → latest successful run → Artifacts** to download them. Workflow artifacts expire after 30 days, so save a local copy.

For a local build from the Android project root:

```bash
gradle --no-daemon testDebugUnitTest assembleDebug
```

APK output:

```text
app/build/outputs/apk/debug/app-debug.apk
```
