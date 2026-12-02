<div align="center">

# WordBridge

**A word ladder puzzle game that makes data structures and algorithms visible.**

[![JavaScript](https://img.shields.io/badge/JavaScript-ES2020+-f7df1e?logo=javascript&logoColor=1f1f1f)](gui/)
[![C99](https://img.shields.io/badge/C-99-a8b9cc?logo=c&logoColor=ffffff)](dsa-wordBridge-terminal/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=ffffff)](https://nodejs.org/)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Terminal-6d6875)](#getting-started)

Transform a start word into a goal word by changing exactly one letter at a time.  
Every intermediate word must exist in the dictionary.

**CAT -> COT -> DOT -> DOG**

</div>

---

## Preview

<div align="center">

### Main Game

<img src="screenshots/screenshot_main.jpg" alt="WordBridge main gameplay screen" width="90%">

The warm, literary-themed interface for the interactive word ladder.

### Campaign, Daily Challenge, and Progress

<img src="screenshots/screenshot_levels.jpg" alt="WordBridge campaign levels dialog" width="49%">
<img src="screenshots/screenshot_daily.jpg" alt="WordBridge daily challenge screen" width="49%">

<img src="screenshots/screenshot_stats.jpg" alt="WordBridge progress and achievements dialog" width="49%">

### Visual BFS Solver

<img src="screenshots/screenshot_solver.jpg" alt="WordBridge BFS path explorer" width="90%">

Explore the shortest ladder, step through each move, and inspect BFS search details.

</div>

---

## About

WordBridge is an educational word puzzle built by **Prachi Tiwari**. It combines a polished browser game with a standalone C99 terminal implementation, making the algorithms behind gameplay easy to understand and test.

The project includes:

- 53 progressively unlocked campaign puzzles
- A date-based Daily Challenge
- Random, challenge, and custom puzzles
- A shortest-path BFS solver with replay controls
- Undo and redo using two stacks
- Progress, win statistics, streaks, and achievements
- Light and high-contrast accessibility options
- Separate browser and terminal implementations

---

## Play Modes

| Mode | Description |
|---|---|
| **Campaign** | Complete 53 curated levels to unlock the next puzzle. |
| **Daily** | Solve one puzzle selected for the current local date. |
| **Challenges** | Revisit and replay all curated challenges. |
| **Random** | Generate a fresh puzzle at each start. |
| **Custom** | Choose your own valid start and goal words. |

---

## Features

### Browser Game

- Interactive letter tiles and an on-screen keyboard
- Shortest-path hints and an animated BFS replay
- Campaign progress, Daily streaks, achievements, and statistics
- Full keyboard controls and dialog focus management
- Reduced motion, high contrast, and sound preferences
- Browser-only storage through `localStorage`

### C Terminal Game

- Standalone C99 implementation
- BFS shortest-path solver
- Dictionary binary search and sorted dynamic array
- Undo and redo game history
- Algorithm overview and benchmark menus
- Separate terminal progress storage

---

## How to Play

1. Start with the word shown as **START**.
2. Select a letter tile.
3. Change it to a letter that creates a valid dictionary word.
4. Change exactly one letter per move.
5. Reach the word shown as **GOAL**.

Use **Hint** for the next optimal letter change. Use **Undo** and **Redo** to move through your ladder history. Open **BFS Path Explorer** to see the shortest solution and replay every step.

### Keyboard Controls

| Key | Action |
|---|---|
| `A-Z` | Change the selected letter |
| `Enter` | Submit the current word |
| `Backspace` | Restore the selected tile |
| `Left` / `Right` | Move between letter tiles |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Escape` | Close the active dialog |

---

## Algorithms

WordBridge turns the puzzle into an implicit graph:

- Each dictionary word is a vertex.
- Two words are connected when they differ by exactly one letter.
- BFS finds the shortest valid word ladder.
- Hamming distance verifies that a move changes one position.
- A dual stack stores undo and redo history.
- A doubly linked list navigates the replay path.
- Binary search validates submitted dictionary words.

| Data Structure / Algorithm | Purpose |
|---|---|
| BFS + FIFO queue | Find the shortest word ladder |
| Binary search | Validate words in O(log n) time |
| Hamming distance | Enforce one-letter moves |
| Dual stacks | Support undo and redo |
| Doubly linked list | Navigate solver replay forward and backward |
| Sorted dynamic array | Organize browser dictionary words |
| Quicksort | Sort the terminal dictionary |

The browser engine is implemented in [`gui/dsa-engine.js`](gui/dsa-engine.js). The terminal implementation is in [`dsa-wordBridge-terminal/src/`](dsa-wordBridge-terminal/src/) and [`include/`](include/).

---

## Getting Started

### Browser Game

**Requirements:** Node.js 18+ and a modern browser.

**Windows**

```powershell
run.bat
```

Or start it manually:

```powershell
node server.js
```

**macOS / Linux**

```bash
./run_gui.sh
```

Then open [http://localhost:3000](http://localhost:3000). Stop the server with `Ctrl+C`.

You may also open `gui/index.html` directly, but the local server is recommended.

### C Terminal Game

**Requirements:** A C99 compiler and optional GNU Make.

**Windows**

```powershell
run_terminal.bat
```

Manual build:

```powershell
cd dsa-wordBridge-terminal
mingw32-make
.\wordbridge.exe
```

**macOS / Linux**

```bash
./run_terminal.sh
```

---

## Tests

Browser DSA tests:

```powershell
node --test tests/dsa-engine.test.cjs
```

C terminal tests:

```powershell
cd dsa-wordBridge-terminal
mingw32-make test
```

On systems with `make`:

```bash
cd dsa-wordBridge-terminal
make test
```

---

## Project Structure

```text
WordBridge/
├── gui/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   ├── dsa-engine.js
│   ├── audio.js
│   └── dictionary-data.js
├── src/
├── include/
├── dsa-wordBridge-terminal/
├── data/
├── tests/
├── screenshots/
├── server.js
├── run.bat
├── run_gui.sh
└── run_terminal.bat
```

---

## Data and Privacy

WordBridge does not send game activity to an external server. Browser campaign progress, Daily streaks, statistics, achievements, and accessibility preferences are stored only in your browser's `localStorage`.

Clearing site data removes those browser saves. Terminal and browser progress are separate.

---

<div align="center">

## Author

**Prachi Tiwari**

[GitHub](https://github.com/tiwariprachi3007)

**Build bridges, one letter at a time.**

</div>
