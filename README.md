<div align="center">

<img src="assets/logo.svg" alt="Chessy logo" width="64" height="64" />

# Chessy

**Terminal Chess Engine and Game**

CLI chess game built in C++17 with full rule validation, Zobrist repetition tracking, FEN import/export, and CSV save persistence.

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17" />
  <img src="https://img.shields.io/badge/Compiler-g%2B%2B-659AD2?style=flat-square&logo=gnu&logoColor=white" alt="g++" />
  <img src="https://img.shields.io/badge/Build-Make-A42E2B?style=flat-square&logo=gnu&logoColor=white" alt="Make" />
  <img src="https://img.shields.io/badge/Notation-FEN-4A5568?style=flat-square" alt="FEN" />
</p>

<p>
  <a href="#architecture-and-stack">Architecture</a> ·
  <a href="#rules-and-engine">Rules</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#gameplay">Gameplay</a> ·
  <a href="#save-format-and-fen">Save format</a> ·
  <a href="#screenshots">Screenshots</a>
</p>

</div>

Chessy runs a complete two-player chess match in the terminal using square-to-square coordinates (such as `e2`, then `e4`) instead of standard algebraic notation. Selecting a piece prints its legal destinations with capturable squares highlighted in red. The engine validates pins, castling, en passant, and pawn promotion, tracks draws including threefold repetition and the 50/75-move rules, and lets you resume matches from `SavedGames.csv` or any Forsyth-Edwards Notation (FEN) string.

## Demo

https://github.com/user-attachments/assets/56ca9387-7b36-49fa-8bd1-1eef41922fe3


## Architecture and stack

A single `game` loop drives terminal I/O and delegates position state, move legality, and draw detection to `board`. Piece instantiation goes through `piece_factory`, keeping board setup and FEN loading separate from individual piece subclasses.

| Component | Implementation |
| :--- | :--- |
| Language | C++17 (`-std=c++17 -Wall -Wextra`) |
| Build system | GNU `make` with `g++`, producing the `chessy` executable |
| Game loop | `src/game.h`, `src/game.cpp` (turn loop, input parsing, ANSI output, CSV saves) |
| Board and rules | `src/board.h`, `src/board.cpp` (board state, attack checks, pins, draw rules, FEN) |
| Pieces | `src/pieces/` (`piece` base class, `piece_factory`, and six piece implementations) |
| Utilities | `src/helpers.h`, `src/helpers.cpp` (coordinate conversion, promotion prompt, FEN splitting) |
| Persistence | `SavedGames.csv` (`DateTime,SaveName,FEN`) |

<details>
<summary>Repository layout</summary>

```text
Chessy/
├── src/
│   ├── main.cpp       Entry point and main menu loop
│   ├── game.h/.cpp    Interactive CLI loop, saveGame(), and loadGame()
│   ├── board.h/.cpp   8x8 board state, Zobrist hashing, draw detection, and buildFEN()
│   ├── helpers.h/.cpp Coordinate conversions, promotion input, screen clear, FEN parser
│   └── pieces/        piece base class, piece_factory, pawn, knight, bishop, rook, queen, king
├── assets/
│   └── logo.svg       SVG logo derived from the cover palette
├── Makefile           Builds the chessy binary with g++ (-std=c++17 -Wall -Wextra)
├── SavedGames.csv     Append-only CSV store for saved games
└── Screenshots/       Terminal screenshots of gameplay and save loading
```

</details>

## Rules and engine

Every piece subclass implements move generation and movement logic against the `board` state:

- Standard piece movement, pawn promotion prompts, en passant captures, and castling on both flanks.
- Legal move filtering checks `AttackedBy` and `isPinned`, blocking moves that leave the active king in check.
- Board rendering flips each turn (`printBoardW()` and `printBoardB()`), and capturable target squares print in red with ANSI escape codes (`\x1b[31m`).

### Game state and draw detection

The game loop evaluates end conditions automatically:

| Condition | Handling |
| :--- | :--- |
| Checkmate | Announces the winning side and ends the match |
| Stalemate | Ends in a draw when the side to move has no legal moves and is not in check |
| Insufficient material | Ends in a draw automatically when neither side can force mate |
| Threefold repetition | Ends in a draw when a 64-bit Zobrist position hash repeats three times |
| 50-move rule | Prompts the player (`y/n`) to claim a draw |
| 75-move rule | Ends in a draw automatically |

Zobrist hashing in `board` stores random `uint64_t` keys for every piece, color, and square (`zobristTable[6][2][64]`), side to move (`WhiteTurnkey`), four castling rights (`castlingKeys[4]`), and eight en passant files (`enPassantFileKeys[8]`). Position counts live in `zobristHistory` (`unordered_map<uint64_t, int>`).

## Quick start

Prerequisites: `g++` with C++17 support and `make`.

```bash
git clone https://github.com/ysfw/Chessy.git
cd Chessy
make
./chessy
```

To remove compiled object files and the `chessy` binary:

```bash
make clean
```

On Windows, switch the console code page to UTF-8 before running so Unicode chess pieces render correctly:

```bash
chcp 65001
```

## Gameplay

### Main menu

```text
--- Chessy ---
1. New Game
2. Load from FEN
3. Load Saved Game
4. Exit
Choose an option:
```

| Option | Action |
| :--- | :--- |
| `1` | Starts a standard game from the initial position |
| `2` | Prompts for a FEN string and opens that position |
| `3` | Lists entries from `SavedGames.csv` so you can resume one (or enter `0` to cancel) |
| `4` | Exits the program |

### In-game commands

| Input | Action |
| :--- | :--- |
| `<file><rank>` (for example, `e2`) | Selects the piece on that square and prints its legal moves (red for captures) |
| `<file><rank>` (after selecting a piece) | Moves the selected piece to that destination square |
| `back` | Clears the current selection so you can pick another piece |
| `save` | Prompts for a save name and appends the current position to `SavedGames.csv` |
| `exit` | Quits the current match |

## Save format and FEN

`game::saveGame()` appends rows to `SavedGames.csv` in the working directory using three comma-separated columns: `DateTime,SaveName,FEN`.

```csv
Fri Sep 19 17:51:17 2025,a,rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1
Mon Sep 22 19:58:20 2025,Test,r3kq2/2R1P2p/4Qnp1/p2p4/Pp3PP1/1P6/8/B3K2R b Kq a3 0 1
```

`board::boardFromFEN()` parses a FEN string back into a `board*` for both option `2` and saved game loading. Invalid or malformed FEN strings print an error and return to the menu.
