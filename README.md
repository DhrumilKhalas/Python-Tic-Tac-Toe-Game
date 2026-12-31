# Tic Tac Toe Game (Python)

A command-line **two-player Tic Tac Toe** game. Players X and O take turns choosing a cell by its number, and the game announces the winner as soon as someone completes a row, column or diagonal.

## How to play

The board shows a number in each empty cell. On your turn, type the number of the cell you want:

```
0 | 1 | 2
--|---|--
3 | 4 | 5
--|---|--
6 | 7 | 8
```

X always goes first, then the players alternate.

## How it works

- **Board state:** two lists of 9 values, `xState` and `zState`, mark which cells belong to X and O (1 for taken, 0 for empty).
- **`printBoard()`** shows `X`, `O` or the cell number for each position.
- **`checkWin()`** tests all 8 winning lines (3 rows, 3 columns and 2 diagonals) by adding up each player's values along the line; a sum of 3 means that player won.

## How to run

```bash
python main.py
```

Example ending:

```
X won the match!
X | X | X
--|---|--
O | O | 5
--|---|--
6 | 7 | 8
Match over!
```

Requires Python 3 only (no external packages).
