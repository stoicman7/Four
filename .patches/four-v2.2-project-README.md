# Four — Live Connect Four Coach

Four is a native Android floating assistant for the Connect Four board in the supplied game screenshots. It reads the visible 7 × 6 board locally, recognises teal and pink discs, reconstructs the current position, determines whose turn it is, and recommends a column.

## What's new in 2.2

- Choose **I STARTED** or **OPPONENT STARTED** directly in the floating card. The choice can be changed at any time, including after several moves have already been played. The app recalculates the turn from the current board without resetting the match.
- Start the coach after a match is already underway. Four reconstructs the move history from the discs currently visible on the board; no blank-board setup or move-by-move logging is required.
- The expanded card is wider and easier to move, with a large **MOVE** handle. It docks to the nearest screen edge.
- Card contents scroll on shorter screens or with larger Android text settings. Detail messages wrap instead of being silently cut off, and footer labels can use two lines.
- Analysis results are published only if they match the currently selected starter role, preventing a stale recommendation from appearing after a role change.

## Android compatibility

- Android 8.0 (API 26) and newer.
- Native Java application; no WebView, account, server, analytics, or internet permission.
- Uses Android MediaProjection for local screen capture and a movable `TYPE_APPLICATION_OVERLAY` panel.
- Debug APK for personal installation/testing.

## How to use it

1. Open Four and start the live screen coach. The game may already have moves on its board.
2. Grant **Display over other apps** and approve the Android screen-capture prompt.
3. Return to Connect Four. Four reads the current position automatically.
4. Expand the floating bubble. Under **WHO PLAYED FIRST?**, select **I STARTED** or **OPPONENT STARTED**. This control remains available throughout the match and does not clear the board.
5. The floating card shows whose turn it is and recommends a column when it is your turn.
6. Drag the **MOVE** handle to reposition the expanded card, or drag the compact bubble. The panel docks to the nearest screen edge. Tap the downward chevron to collapse; tap × to stop the coach.

For this game's board palette, teal is player one and pink is player two. The starter control records which person controlled teal at the start of the match. Four then uses the number of discs currently visible to determine the next turn.

## Screen recognition and privacy

Four uses on-device pixel analysis, not OCR or an online vision service. It detects the game's wood/dark-hole board pattern, samples all 42 wells, classifies discs, checks gravity and legal alternating play, and rejects invalid positions. When the board is hidden, partly covered, animating, or not recognised confidently, the panel reports that it cannot read the board rather than inventing a move.

The reader was tested against both supplied screenshots: the six-disc position and the one-disc position. It also rejects blank screens and impossible floating discs. A local smoke test reconstructs the six-disc position and checks both starter settings against that same already-populated board.

Recognition is tuned to the **wood / dark hole / teal / pink** style in the supplied screenshots. It is not claimed to recognise every Connect Four app, theme, device orientation, colour palette, or layout. Verify the first live reading on your device before relying on a recommendation.

Captured frames are processed in memory only. Four does not save screenshots, record video, transmit screen content, or request internet access. Android's screen-capture permission remains active only for the live session; stop the coach to end it.

## Move analysis

The local solver checks immediate wins and single-column forced blocks first, then uses iterative-deepening negamax, alpha-beta pruning, centre-first move ordering, and a transposition table with a bounded search budget. The panel reports the reason or completed search depth. Tactical wins and blocks are checked directly; other moves are the strongest continuation found within the local search budget, not a guarantee that every position is mathematically solved.

## Build and download

The GitHub Actions workflow reconstructs the source archive, applies the 2.2 update patch, runs solver, screen-reader, and turn-logic unit tests, builds the APK with JDK 17, Gradle 8.9, and Android SDK Platform 35, and publishes two artifacts:

- `four-debug-apk` — installable debug APK.
- `four-source-code` — complete Android project source ZIP.

Open **Actions → Build Four APK → latest successful run → Artifacts** to download them. Workflow artifacts expire after 30 days, so save a local copy.

For a local build from the Android project root:

```bash
gradle --no-daemon testDebugUnitTest assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`.
