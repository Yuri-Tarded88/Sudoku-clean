# Sudoku

A clean, **offline** Sudoku for Android and Windows. Dark and light themes, no ads, no accounts, unlimited hints and mistakes, hints that actually teach you the trick, and a **daily puzzle** that is the same for everyone who plays on the same date.

- [Download](#download)
- [How to play](#how-to-play)
- [Difficulty levels and solving methods](#difficulty-levels-and-solving-methods)
- [Daily puzzle](#daily-puzzle)
- [Hints](#hints)
- [Settings, statistics and backups](#settings-statistics-and-backups)
- [Data and privacy](#data-and-privacy)
- [How it works](#how-it-works)
- [Build and release pipeline](#build-and-release-pipeline)
- [Repository layout](#repository-layout)
- [Roadmap](#roadmap)
- [Development history](#development-history)

---

## Download

### Android

Every successful build publishes a release automatically.

| What | Link |
|---|---|
| Latest release page | https://github.com/Yuri-Tarded88/Sudoku-clean/releases/latest |
| Direct APK download | https://github.com/Yuri-Tarded88/Sudoku-clean/releases/latest/download/Sudoku.apk |

1. Open the link on your phone and download `Sudoku.apk`.
2. Open the file. If Android asks, allow installing from this source. If Play Protect warns you, choose **Install anyway**.
3. To update, install a newer `Sudoku.apk` over the old app. Your saved game and statistics are kept, because every build is signed with the same key.

If Android says **"App not installed"**, the copy on your phone was signed with a different key (this only happened with very early builds). Uninstall it once, then install the new APK. Samsung phones: also check that *Auto Blocker* is not blocking the install.

When the phone is online, **Settings** tells you if a newer build exists.

### Windows

| File | Use it for |
|---|---|
| `Sudoku-Setup-1.1.0.exe` | A normal installer: Start menu and desktop shortcuts, no administrator rights needed. Designed to upgrade an older installed version in place. |
| `Sudoku-1.1.0-portable.exe` | One file, nothing to install. Starts a few seconds slower. |

Windows will say "Windows protected your PC" because the app is not code-signed. Click **More info**, then **Run anyway**. Saved data lives in `%APPDATA%\sudoku-offline` and is shared by the installed and portable versions.

> The Windows build (1.1) is older than the Android app. It does not yet include the scan-friendly Normal/Hard puzzles or the smarter hints (see [Roadmap](#roadmap)).

---

## How to play

- **Tap a cell** to select it. Its row, column and 3x3 box are highlighted, and every copy of its number **glows**, including matching pencil notes.
- **Tap a number below the board** to fill the selected cell. If the selected cell is already filled correctly (or nothing is selected), the tap instead **lights up every copy of that number** on the board. Tap it again to switch the light off.
- A number button **disappears** once all nine copies are placed. The small figure under each number shows how many are still missing.
- **Notes** toggles pencil marks. **Erase** clears a cell. **Undo** takes back your last move (up to 120 moves; mistakes already counted are not refunded). **Hint** fills one cell and explains why. **Pause** hides the board and stops the timer. The game also pauses by itself when you leave the app, and it saves automatically.
- Wrong numbers turn red and count as a mistake (can be switched off, see [Settings](#settings-statistics-and-backups)).

**Keyboard (PC):**

| Key | Action |
|---|---|
| `1`-`9` | Place a number (or toggle a note in notes mode) |
| Arrow keys | Move the selection |
| `Backspace` / `Delete` / `0` | Erase |
| `N` | Notes on/off |
| `U` or `Ctrl+Z` | Undo |
| `P` | Pause / resume |
| `Esc` | Close the open window |
| `F11` | Full screen (Windows app) |

**Android back button:** closes the open window, otherwise resumes a paused game, otherwise clears the selection, and finally asks you to press back again within 2 seconds to exit.

---

## Difficulty levels and solving methods

Difficulty is mostly about **how many numbers are given** and **which solving tricks you need**. Every puzzle has exactly one solution.

### The solving methods, in plain language

A *group* is any row, column or 3x3 box.

| # | Method | What you do | Technical name |
|---|---|---|---|
| 1 | **Last number** | A group has 8 numbers, so the 9th goes in the one empty cell. | full house / last digit |
| 2 | **Only spot in a box** | Pick a digit, say 7. In this box every other empty cell is blocked by a 7 in its row or column, so only one cell can take it. | hidden single (box) |
| 3 | **Only spot in a row or column** | The same idea along a row or column. Harder to see, because it stretches over three boxes. | hidden single (line) |
| 4 | **Single-candidate cell** | Look at one cell. Its row, column and box together already contain 8 of the 9 digits, so only one is left. The hardest of the simple tricks, because you must check three groups at once. | naked single |
| 5 | **Advanced tricks** (DSC only) | Locked candidates (pointing pairs, box-line reduction), pairs and triples, X-Wing, XY-Wing and beyond. | |

Tip: filling in **notes** turns method 4 into "a cell with only one note left".

### The levels

| Level | Given | Empty | What the generator guarantees | What you will use |
|---|---|---|---|---|
| **Easy** | 45 | 36 | Solvable by scanning, never needs method 4. | Methods 1 and 2 in practice. |
| **Normal** | 33 | 48 | Solvable by scanning, never needs method 4, and needs at least one method 3 move. | Methods 1-3. |
| **Hard** | 31 | 50 | Same rules as Normal, with two fewer numbers. | Methods 1-3, longer chains. |
| **Expert** | 29 | 52 | Solvable with methods 1-4, needs at least one method 3 move. May force a single-candidate cell (roughly 1 puzzle in 4). | Methods 1-4. |
| **DSC** | 25 | 56 | A single solution, nothing more. Roughly half can be solved with methods 1-4; the rest need advanced tricks or guessing. | Anything. |
| **Daily** | 31 | 50 | Hard rules as they were when the daily puzzle was introduced (frozen, see below). | Methods 1-4. |

Normal, Hard and Expert use the same toolbox. They differ in how many cells are empty, so the work gets longer and the obvious starting points rarer. Easy to Expert never require guessing.

The "scanning" guarantee on Easy, Normal and Hard means a player who checks every digit in every group always has a move available. Expert deliberately keeps the older rules, so the occasional single-candidate cell is part of the challenge.

---

## Daily puzzle

Open **New game**, then **Daily puzzle**. Today's date selects the puzzle, so it is identical on every device with the same date, **with no internet needed**. Make it a family race.

- Always Hard difficulty: 31 numbers, solvable with methods 1-4.
- Your **streak** counts consecutive days with a solved daily. Replaying a solved daily does not count twice.
- Progress is saved, so you can switch to another game and come back.
- The date is the phone's local date.

**For developers:** the daily generator is deterministic. The date string is hashed (FNV-1a) into a seed for a small PRNG (mulberry32), and every random choice during generation goes through it. Changing the generator rules would give different people different puzzles, so the daily keeps its original rules, while Easy, Normal and Hard are free to change. A regression check compared old and new builds across 60 dates and found them identical.

---

## Hints

Tapping **Hint** with no cell selected finds the **easiest move on the whole board**, fills it in, and explains it in plain language:

1. **Last number:** the group has only one empty cell left.
2. **Only spot:** a digit has just one place to go in a box (boxes are checked first), then in a row or column. The trick is named in the text.
3. **Only choice:** a single-candidate cell, used only when nothing easier exists.

With a cell selected, the hint reveals that cell. If it has no simple explanation, the text says so and suggests tapping Hint with nothing selected. If you have placed a wrong number, the hint tells you first. Hints are unlimited but are counted, shown at the top and in your statistics.

---

## Settings, statistics and backups

**Settings**
- **Appearance:** Dark or Light theme. Light mode follows the sudoku.com look: white board, blue numbers you typed, pale-blue highlights. On Android the status bar follows the theme.
- **Instant error checking:** on by default. Off turns the game into a pure challenge: wrong numbers are not marked, mistakes are not counted, and you can overwrite any number you typed.
- **3-mistake limit:** the game ends after three mistakes. You can retry the same puzzle or start a new one. Needs error checking.
- **Back up / restore statistics:** a text backup code (see below).
- Version number, and an update notice when online.

**Statistics**
- Overview tiles: games solved, time spent solving, flawless solves (no mistakes, no hints), flawless streak, daily streak and best, dailies solved.
- A table per level: solved, average, shortest and longest time.
- A bar chart of your latest solve times per level, with your average and best.
- Your 10 most recent games and your recent averages for mistakes and hints.

**Backup code:** Settings shows a code starting with `SUDOKU1:`. On Android use **Copy** or **Share**; on PC use **Copy** or **Save file**. Paste the code into the restore box on any device and press **Import**. Importing **replaces** the statistics on that device. The code contains your statistics, daily streak and game history, but not the game in progress.

---

## Data and privacy

Everything stays on your device in the app's local storage. There are no accounts, no ads and no analytics. The only network request the app can ever make is the optional update check, which asks `api.github.com` for the latest release, and only while Settings is open and the phone is online. If it fails, nothing happens.

Storage keys (for developers): `sudoku-save` (current game), `sudoku-stats`, `sudoku-hist` (last 100 solves), `sudoku-extra` (totals and flawless streaks), `sudoku-daily`, `sudoku-daily-game`, `sudoku-settings`. The backup code is `SUDOKU1:` followed by base64 of a JSON object with `app`, `v`, `stats`, `daily`, `h` and `x`.

---

## How it works

**One file.** The whole game is `www/index.html`: HTML, CSS and JavaScript, no libraries, no build step, no network. Open it in any browser to play or to test changes.

**Puzzle generation** (runs on the device):
1. Build a full random valid grid with a backtracking solver.
2. Remove numbers one at a time. Each removal is kept only if the puzzle still has exactly one solution (checked with a solution counter that stops at 2).
3. Removals are random, with one limit: no row, column or box may keep more than 6 given numbers. Sparse boxes (even empty ones) are allowed, as on sudoku.com.
4. For 29+ givens the result must also be solvable with simple "singles" (methods 1-4).
5. Normal, Hard and Expert additionally must need at least one row/column "only spot" move. Easy, Normal and Hard must also pass `scanOnly()`, which proves a scanner never needs a single-candidate cell.

Difficulty here is measured by the techniques a puzzle needs, not just the number of givens, the way the better Sudoku apps do it. Simulation results behind the rules above: before the scan filter a perfect scanner got stuck in about 9% of Normal and 13-17% of Hard puzzles; after it, 0%. Expert stays near 24%.

**Speed.** The board only redraws cells that actually changed, input reacts on touch-down instead of finger-lift, and highlight fades were removed. Generating a Normal game takes around 0.3 s on a phone-class CPU (worst case about 1.5 s).

**Theming.** All colours are CSS variables. `html[data-theme=light]` overrides them. A tiny script in `<head>` applies the saved theme before the page paints, so light-mode users never see a dark flash.

**Android integration without a bundler.** The app is wrapped with [Capacitor](https://capacitorjs.com/) 6. Because the page is plain HTML, it talks to the native side through the functions that the Android bridge really provides (`Capacitor.addListener`, `Capacitor.nativePromise`). Plugins: `@capacitor/app` (back button, exit), `@capacitor/share` (share sheet), `@capacitor/status-bar` (status bar colour). Installing the App plugin makes Android hand the back button to the page, which is why the page must register a handler.

**Windows.** An [Electron](https://www.electronjs.org/) shell (`windows/main.js`) loads the same page, removes the menu, sizes the window to fit the screen, and adds `F11` full screen. `electron-builder` produces the portable exe, and the installer is a standard NSIS installer.

---

## Build and release pipeline

Android builds run on GitHub Actions (`.github/workflows/build.yml`) on every push to `main`, or manually from the **Actions** tab (**Run workflow**). The steps:

1. Stamp the build number into the page (`__BUILD__`), which Settings shows and the update check compares.
2. `npm install`, then `npx cap add android` creates the Android project fresh each time.
3. Apply the launcher icon from `icons.zip` (adaptive and legacy icons, black background).
4. Set the version code to the run number and point Gradle at the fixed signing key `debug.keystore`.
5. Build the APK with Gradle (`assembleDebug`).
6. Print the signing fingerprint of the repository key and of the built APK. They must match in every build (it starts with `E7:8E:42:20`).
7. Upload the APK as a workflow artifact and publish a GitHub Release tagged `build-N` with the asset `Sudoku.apk`.

**To ship a change:** edit `www/index.html` on GitHub (pencil icon), commit, wait for the green check mark, then install from the Releases link. If the release step fails with "Resource not accessible by integration", set *Settings > Actions > General > Workflow permissions* to **Read and write**.

**Signing note:** `debug.keystore` is committed on purpose, so updates install over each other and keep user data. It is a throwaway key, fine for sideloading, but **not suitable for the Play Store**.

**Windows build:** `windows/` contains the Electron project and `.github/workflows/build-windows.yml` builds both exes on a Windows runner. It copies `www/index.html` into the Windows project, so the game file is maintained in one place only.

---

## Repository layout

```
.
├── www/index.html                  the entire game
├── package.json                    Capacitor and plugin versions
├── capacitor.config.json           app id and name
├── icons.zip                       Android launcher icons
├── HOW-TO.txt                      old update notes (can be deleted)
├── debug.keystore                  fixed signing key (see signing note)
├── .github/workflows/
│   ├── build.yml                   Android build + automatic release
│   └── build-windows.yml           (optional) Windows build
├── windows/                        (optional) Electron project for the PC version
└── README.md
```

---

## Roadmap

- **Scoring system** based on time and difficulty, with per-level "par" times set from real play data (the backup code already contains the history needed for this).
- **Windows refresh** with the scan-friendly puzzles and the smarter hints.
- **Optional extras:** an auto-fill-notes button, and a two-step hint (point at the area first, reveal the cell on a second tap).
- **Play Store:** a one-time developer fee, a closed test with testers before production for new personal accounts, a proper secret signing key stored in GitHub Secrets, a unique app id, an original logo, and a short privacy policy.

**Known limitations:** difficulty is an approximation, since two puzzles of the same level can feel different; DSC may require guessing; the Windows installer and exes are unsigned; the update check has the repository name built in.

---

## Development history

1. **Core game:** dark theme, row/column/box highlight, glowing matching numbers, disappearing number buttons, three-plus difficulty levels, notes, hints, pause.
2. **Android and Windows apps:** Capacitor APK built on GitHub, Electron exe for PC.
3. **Quality passes:** balanced puzzle generation, new-game window, statistics, backup and restore, undo, snappier input, back-button handling, glow fixes.
4. **Daily puzzle** with streaks, **automatic releases**, a fixed signing key so updates keep your data, a custom launcher icon.
5. **Game options and themes:** error-checking switch, 3-mistake limit, light mode, richer statistics with charts and history.
6. **Fairer puzzles and smarter hints:** Easy, Normal and Hard never force a single-candidate cell, and hints always show the easiest move first.

---

## License

No license has been chosen yet, so by default all rights are reserved by the author. Add a `LICENSE` file if you want others to be able to reuse the code.
