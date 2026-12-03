# ChessGame-EN

Console chess game written in Java. The original goal, as described in the repository, was to run the game in a text environment (including MS-DOS-style terminals). Moves are entered as chess positions (for example `e2` and `e4`).

The entry point is `application.Program`. It starts a `ChessMatch`, prints the board through `UI`, reads source and target positions from standard input, highlights legal moves, and keeps a list of captured pieces. `ChessException` and invalid input are caught so the loop can continue.

## Requirements

- A Java Development Kit (Java 8 or later is sufficient)

## How to run

From the `src` directory, compile the packages and start the program:

```bash
cd src
javac application/Program.java
java application.Program
```

`javac` will compile the `application`, `chess`, `chess.pieces`, and `boardgame` sources that `Program` depends on. When the game is running, type the source square, then the target square, and press Enter after each prompt.

## Layout

| Path | Contents |
| --- | --- |
| `src/application/Program.java` | Main loop |
| `src/application/UI.java` | Board rendering and input parsing |
| `src/chess/` | Match rules, positions, colors, and pieces |
| `src/boardgame/` | Generic board types |

The existing `.gitignore` is left unchanged.
