# Crimson court chess

A 3D animated chess game that runs in your browser. Play the computer, play a friend on the same screen, or watch the computer play itself.

**[Play it now](https://arvindsinha1218.github.io/chess-3d/)**

![The chess board after 1. e4 d5, with the game controls on the right](screenshot.jpg)

## Start the game

Open **https://arvindsinha1218.github.io/chess-3d/** in a modern browser. There is nothing to install and no account to create.

To run your own copy, download or clone this repository and open `index.html`. There is no build step.

Either way, you need an internet connection, because the page loads Three.js and its fonts from the web, and a browser with WebGL turned on.

## How to play

You start as White against the computer on Medium.

1. **Pick a piece.** Click it, and the squares it can move to light up. Dots are empty squares and rings are captures.
2. **Move it.** Click a lit square, or drag the piece there.
3. **Wait for the reply.** The computer moves, then it is your turn again.

The aim is checkmate: attack the enemy king so that it cannot escape. When a king is in check, its square glows red and you must deal with the check on that move.

At checkmate, the losing king topples over:

![The black king lying on its side in front of the white queen, after checkmate on move 23](checkmate.jpg)

### How each piece moves

| Piece | Moves |
| --- | --- |
| Pawn | One square forward, or two from its starting square. Captures one square diagonally forward. |
| Knight | In an L: two squares one way and one to the side. It can jump over other pieces. |
| Bishop | Any distance diagonally. |
| Rook | Any distance along a row or column. |
| Queen | Any distance in any direction. |
| King | One square in any direction, but never into check. |

### Special moves

- **Castling:** select the king and move it two squares towards a rook. The rook moves by itself. Neither piece may have moved before, the squares between them must be empty, and the king cannot castle out of, through or into check.
- **En passant:** if an enemy pawn moves two squares and lands beside your pawn, you can capture it as if it had moved only one. You must do it on your very next move.
- **Promotion:** when a pawn reaches the far side, choose a queen, rook, bishop or knight to replace it.

### Draws

The game ends in a draw on stalemate, when the same position comes up three times, after fifty moves by each side without a capture or pawn move, or when neither side has enough pieces to checkmate.

## Controls

| To do this | Mouse or touch | Keyboard (click the board or Tab to it first) |
| --- | --- | --- |
| Choose a square | Click or tap | Arrow keys |
| Select or move a piece | Click or tap, or drag the piece | Enter or Space |
| Cancel a selection | Click the piece again | Esc |
| Turn the camera | Drag the background | |
| Zoom | Scroll, or pinch | |
| Full screen | Full screen button, top right of the board | F to turn on or off, Esc to leave |

## Game options

- **Game:** Against computer, Two players, or Watch computer.
- **Level:** Easy makes mistakes on purpose, Medium looks a few moves ahead, and Hard thinks for up to about two seconds a move.
- **You play:** White or Black. You can switch sides in the middle of a game.
- **Undo:** takes back the last move. Against the computer, it takes back your move and the reply together. It is off in Watch computer.
- **Hint:** highlights a suggested move, worked out at the Hard level.
- **Flip board:** turns the board around. In a two-player game it does not turn by itself.
- **Full screen:** fills the screen with the board and keeps Undo and Hint within reach. On iPhone it fills the browser window instead.
- **Sound:** on or off.

Your game is saved in your browser, so you can close the page and carry on later.

## How it works

Everything is in `index.html`:

- **Rules and computer player:** a small chess engine written in plain JavaScript. It searches ahead with alpha-beta pruning, in a background worker so the animation stays smooth.
- **Graphics:** [Three.js](https://threejs.org). The pieces and board are generated in code, so there are no model or image files to load.
- **Reduced motion:** if your device is set to reduce motion, the animations are shortened or turned off.
