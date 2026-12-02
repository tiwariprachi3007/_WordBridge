<div align="center">

<h1>🌉 WordBridge</h1>

<p><strong>A Word Ladder Puzzle Game & DSA Learning Project</strong></p>

<p>
  <img src="https://img.shields.io/badge/Node.js-v18%2B-green?logo=node.js" alt="Node.js">
  <img src="https://img.shields.io/badge/Language-JavaScript%20%7C%20C99-blue" alt="Language">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey" alt="Platform">
  <img src="https://img.shields.io/badge/DSA-BFS%20%7C%20Binary%20Search%20%7C%20Stacks-orange" alt="DSA">
  <img src="https://img.shields.io/badge/License-MIT-purple" alt="License">
</p>

<p>Transform a <strong>start word</strong> into a <strong>goal word</strong> by changing exactly one letter at a time.<br>Every intermediate word must exist in the dictionary.</p>

<br>

> **CAT → COT → DOT → DOG** — that's a word ladder!

<br>

</div>

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Game Modes](#-game-modes)
- [How to Play](#-how-to-play)
- [Keyboard Shortcuts](#-keyboard-shortcuts)
- [How the Solver Works](#-how-the-solver-works)
- [DSA Concepts](#-dsa-concepts)
- [Getting Started](#-getting-started)
  - [Browser Game (GUI)](#browser-game-gui)
  - [Terminal Game (C Console)](#terminal-game-c-console)
- [Run Tests](#-run-tests)
- [Project Structure](#-project-structure)
- [Team](#-team)

---

## 🧠 About the Project

**WordBridge** is a full-featured word ladder puzzle game built as a **Data Structures & Algorithms (DSA) Project-Based Learning (PBL)** submission. It demonstrates core DSA concepts — Binary Search, BFS, Stacks, Doubly Linked Lists — through real, interactive gameplay.

The project ships in **two implementations**:

| Implementation | Description |
|---|---|
| 🌐 **Browser GUI** | Interactive web game with campaign levels, Daily Challenge, stats, achievements, BFS solver, themes, accessibility & more |
| 💻 **C Console** | Standalone terminal game demonstrating the core DSA engine in C99 with its own menus, solver, and benchmarks |

---

## ✨ Features

### Browser Game
- 🎮 **53 Campaign Levels** — curated puzzles with progressive difficulty
- 📅 **Daily Challenge** — a new puzzle every day with streak tracking
- 🤖 **BFS Auto-Solver** — finds the shortest path and replays it step by step
- 💡 **Hint System** — reveals the next optimal move
- ↩️ **Undo / Redo** — full move history with keyboard shortcuts
- 🏆 **Achievements** — unlock badges for milestones and streaks
- 📊 **Stats Dashboard** — win rate, average moves, best time
- 🎨 **Themes** — light and dark mode support
- ♿ **Accessibility** — high contrast, reduced motion, sound toggle
- ⌨️ **Full Keyboard Support** — play entirely without a mouse

### C Console Game
- ⚡ **Fast BFS Solver** — finds shortest word ladder in milliseconds
- 📖 **100k+ word dictionary** — loaded from `data/dictionary.txt`
- 🔬 **DSA Overview menu** — explains algorithms used in-game
- 🧪 **Benchmarking mode** — measure algorithm performance
- 💾 **Progress tracking** — saves campaign progress per session

---

## 📸 Screenshots

<p align="center">
  <img src="screenshots/screenshot_main.jpg" alt="WordBridge main gameplay screen" width="49%">
  <img src="screenshots/screenshot_levels.jpg" alt="WordBridge campaign levels screen" width="49%">
</p>

<p align="center"><em>Interactive gameplay and the 53-puzzle campaign</em></p>

<p align="center">
  <img src="screenshots/screenshot_daily.jpg" alt="WordBridge daily challenge screen" width="49%">
  <img src="screenshots/screenshot_stats.jpg" alt="WordBridge statistics dashboard" width="49%">
</p>

<p align="center"><em>Daily challenges with streak tracking and personal stats</em></p>

<p align="center">
  <img src="screenshots/screenshot_solver.jpg" alt="WordBridge BFS solver and replay" width="80%">
</p>

<p align="center"><em>BFS solver showing the shortest ladder and exploration order</em></p>

---

## 🎮 Game Modes

| Mode | Description |
|---|---|
| **Campaign** | 53 curated levels, unlocked one at a time. Solve a level to unlock the next. |
| **Daily** | One puzzle per day based on your local date. Builds a daily streak. |
| **Challenges** | All 53 puzzles available freely to pick and replay. |
| **Random** | A randomly generated puzzle each time — infinite replayability. |
| **Custom** | Enter any two words and try to bridge them yourself. |

---

## 🕹️ How to Play

1. You are given a **start word** and a **target word** of the same length.
2. **Select a letter tile** (click it, or use `←` / `→` arrow keys).
3. **Type a new letter** to replace it.
4. Press **Enter** to submit the word.
5. Keep making valid one-letter changes until you reach the target!

> ✅ Each submitted word must exist in the dictionary  
> ✅ Each step must change **exactly one** letter  
> ❌ Submitting a non-word or changing multiple letters is rejected  
> ⚠️ Reusing a word already in your ladder is allowed but warns you of a cycle  

**Use the action buttons for help:**

| Button | What it does |
|---|---|
| 💡 **Hint** | Shows the next optimal move from the BFS solution |
| ↩️ **Undo** | Reverses your last move |
| ↪️ **Redo** | Reapplies an undone move |
| 🤖 **Solver** | Auto-solves the puzzle and replays the shortest path |

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `A` – `Z` | Change the selected letter tile |
| `Enter` | Submit the current word |
| `Backspace` | Revert the selected draft letter |
| `←` / `→` | Move selection between letter tiles |
| `Ctrl+Z` | Undo last move |
| `Ctrl+Y` or `Ctrl+Shift+Z` | Redo |
| `Esc` | Close the open dialog |

> Dialogs trap keyboard focus while open and return it to the triggering control when closed — fully accessible.

---

## 🤖 How the Solver Works

The **BFS Auto-Solver** is the heart of WordBridge:

```
Start Word ──► BFS explores all one-letter neighbors ──► Finds shortest path ──► Replays step by step
```

1. The dictionary (`gui/dictionary-data.js`) is loaded into a **sorted array** indexed by word length.
2. For each word, the solver generates **candidate neighbors** — all words differing by exactly one letter — using **Hamming distance** checks.
3. **Breadth-First Search (BFS)** runs on this implicit graph to find the **shortest word ladder**.
4. The resulting path is stored in a **doubly linked list** for forward/backward replay navigation.
5. The BFS Exploration Panel shows each word's visit order and distance from the start (loads up to 200 entries at a time).

---

## 📐 DSA Concepts

| Concept | Used For |
|---|---|
| **Sorted Dynamic Array** | Store and validate dictionary words in O(1) lookup by length bucket |
| **Binary Search — O(log N)** | Validate if a submitted word exists in the dictionary |
| **FIFO Queue + BFS** | Find the shortest word ladder (implicit graph traversal) |
| **Hamming Distance** | Check that a move changes exactly one letter |
| **Dual Stack (Undo/Redo)** | Track forward and backward move history |
| **State Machine** | Manage game states (playing, won, replaying, etc.) |
| **Doubly Linked List** | Navigate the solver replay path forward and backward |
| **Quicksort** | Sort the dictionary in the C terminal implementation |

> The browser DSA engine is in [`gui/dsa-engine.js`](gui/dsa-engine.js).  
> The C implementation is in [`src/`](src/) with headers in [`include/`](include/).

---

## 🚀 Getting Started

### Browser Game (GUI)

#### Requirements
- [Node.js](https://nodejs.org/) (v18 or newer)
- Any modern web browser (Chrome, Firefox, Edge, Safari)

#### Run on Windows

Double-click **`run.bat`** — it starts the server and opens the game automatically.

Or run manually from the project folder:

```powershell
node server.js
```

Then open **[http://localhost:3000](http://localhost:3000)** in your browser.

#### Run on macOS / Linux

```bash
./run_gui.sh
# or
node server.js
```

Then open **[http://localhost:3000](http://localhost:3000)** in your browser.

> Stop the server any time with **Ctrl+C**.

---

### Terminal Game (C Console)

#### Requirements
- A C99 compiler (GCC or Clang)
- GNU Make *(optional)*

#### Run on Windows

Double-click **`run_terminal.bat`** — it compiles and launches the terminal game.

Or compile manually:

```powershell
# Using Make (if installed)
cd dsa-wordBridge-terminal
mingw32-make
.\wordbridge.exe
```

```powershell
# Using GCC directly (from project root)
gcc -std=c99 -Wall -Wextra -O2 -Iinclude `
    dsa-wordBridge-terminal/src/main.c `
    dsa-wordBridge-terminal/src/dictionary.c `
    dsa-wordBridge-terminal/src/solver.c `
    dsa-wordBridge-terminal/src/game.c `
    dsa-wordBridge-terminal/src/display.c `
    -o dsa-wordBridge-terminal/wordbridge.exe
cd dsa-wordBridge-terminal
.\wordbridge.exe
```

#### Run on macOS / Linux

```bash
./run_terminal.sh
# or
cd dsa-wordBridge-terminal
make
./wordbridge
```

The C program loads its dictionary from `data/dictionary.txt` (with `data/sample_words.txt` as a fallback). Both files are included in the repository.

---

## 🧪 Run Tests

#### Browser DSA Engine Tests (Node.js)

No npm packages needed — uses Node.js built-ins only:

```powershell
node --test tests/dsa-engine.test.cjs
```

#### C Core Tests

Covers BFS paths, queue order, and game undo/redo:

```powershell
cd dsa-wordBridge-terminal
mingw32-make test
```

On systems where GNU Make is available as `make`:

```bash
cd dsa-wordBridge-terminal
make test
```

---

## 📁 Project Structure

```
wordbridge/
├── 📄 README.md                    # This file
├── ⚙️  server.js                    # Zero-dependency local web server (Node.js)
├── 🪟  run.bat                      # One-click launcher for Windows (GUI)
├── 🪟  run_terminal.bat             # One-click terminal game launcher for Windows
├── 🍎  run_gui.sh / run_gui.command # GUI launcher for macOS/Linux
├── 🍎  run_terminal.sh/.command     # Terminal launcher for macOS/Linux
│
├── 📁 gui/                          # Browser game (HTML/CSS/JS)
│   ├── index.html                   # Game UI and layout
│   ├── style.css                    # Styling, themes, animations
│   ├── app.js                       # Game controller & UI logic
│   ├── dsa-engine.js                # Pure DSA engine (BFS, Binary Search, Stacks, DLL)
│   ├── audio.js                     # Sound effects
│   └── dictionary-data.js           # Full dictionary (~374 KB, pre-loaded)
│
├── 📁 src/                          # C source files
│   ├── main.c                       # Entry point & menus
│   ├── dictionary.c                 # Dictionary loading & binary search
│   ├── solver.c                     # BFS solver
│   ├── game.c                       # Game logic & undo/redo
│   └── display.c                    # Terminal UI rendering
│
├── 📁 include/                      # C header files
│   ├── common.h
│   ├── dictionary.h
│   ├── display.h
│   ├── game.h
│   └── solver.h
│
├── 📁 data/                         # Dictionary data files
│   ├── dictionary.txt               # Full word list
│   └── sample_words.txt             # Small fallback word list
│
├── 📁 dsa-wordBridge-terminal/      # Standalone C terminal version
│   ├── src/                         # C sources (mirror of root src/)
│   ├── data/                        # Dictionary files for C version
│   ├── Makefile
│   └── README.md
│
├── 📁 tests/                        # Test files
│   └── dsa-engine.test.cjs          # Node.js DSA engine tests
│
└── 📁 screenshots/                  # README screenshots
```

---

## 👩‍💻 Author

**Prachi Tiwari**
- GitHub: [@tiwariprachi3007](https://github.com/tiwariprachi3007)

---

## 💾 Saved Data & Privacy

All game progress is stored in your **browser's `localStorage`** — nothing is sent to any server.

| Data | Stored In |
|---|---|
| Campaign progress | `localStorage` |
| Daily streak | `localStorage` |
| Stats (wins, moves, time) | `localStorage` |
| Achievements / badges | `localStorage` |
| Accessibility preferences | `localStorage` |

> Clearing site data or browser storage will reset all progress. Data is not synced between browsers or devices.

---

<div align="center">

**Made with ❤️ as a DSA PBL Project**

🌉 *Build bridges, one letter at a time.*

</div>
