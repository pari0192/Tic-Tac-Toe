# Tic Tac Toe AI

A Tic Tac Toe desktop game built with Python and Pygame, featuring both Player vs. Player (PvP) and Player vs. AI modes with an unbeatable Minimax AI.

## Features

- **Player vs. AI (`ai`)** and **Player vs. Player (`pvp`)** game modes (starts in `ai` mode by default)
- **Two AI Difficulty Levels**:
  - **Level 0 (Random)**: Picks a random empty square
  - **Level 1 (Impossible)**: Uses the Minimax algorithm to play optimally
- **Win & Draw Detection**: Detects horizontal, vertical, and diagonal wins, draws a winning line across the board, and stops the game on a win or full board
- **Instant Restart**: Reset the board at any time with a single key press

## Tech Stack

- **Python 3**
- **Pygame** — window rendering, drawing, and event handling
- **NumPy** — 3x3 board state representation

## Project Structure

- `tictactoe.py` — Main game loop and `Board`, `AI`, and `Game` classes
- `constants.py` — Window dimensions (`600x600`), grid settings (`3x3`), and color palette
- `snapshots/` — Gameplay screenshots

## Getting Started

### Prerequisites

Install the required dependencies:

```bash
pip install pygame numpy
```

### Run the Game

```bash
python tictactoe.py
```

# Game Instructions

- press 'g' to change gamemode (pvp or ai)
- press '0' to change ai level to 0 (random)
- press '1' to change ai level to 1 (impossible)
- press 'r' to restart the game

# Game Snapshots

## Snapshot 1 - Start
![snapshot1](snapshots/snapshot1.png)

## Snapshot 2 - Circle Win
![snapshot2](snapshots/snapshot2.png)

## Snapshot 3 - Cross Win
![snapshot3](snapshots/snapshot3.png)


## Releases

## Releases

Download the pre-built executable for your operating system from the [GitHub Releases](https://github.com/pari0192/Tic-Tac-Toe/releases) page:

- **Windows**: `TicTacToe-windows.exe` — double-click to run
- **Linux**: `TicTacToe-linux` — make it executable and run:
  ```bash
  chmod +x TicTacToe-linux
  ./TicTacToe-linux
  ```
- **macOS**: `TicTacToe-macos` — make it executable and run:
  ```bash
  chmod +x TicTacToe-macos
  ./TicTacToe-macos
  ```

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.