# Chess PGN Player

A single-file chess PGN viewer and study tool. Open it in any modern browser: no build step, no account, nothing to install.

**[Open the player online](https://shivanshbtr.github.io/chess-pgn-player/)**

![Chess PGN Player screenshot](docs/screenshot.png)

## Features

- **Load games** by pasting PGN, opening a `.pgn` file, or trying the built-in sample. Multi-game files get a game picker.
- **Step through moves** with variations, comments and annotation symbols in a clickable move list.
- **Analyse with Stockfish** (runs in your browser): live evaluation, best-move hints and arrows.
- **Play against the computer** from any position, as White or Black, with adjustable strength and think time.
- **Record your own lines** with a switch, so only the lines you want are saved.
- **Commit** your recorded lines into the game as ordinary variations, with an optional marker comment, then download the updated PGN.
- **Study notes mode**: chapters that have text but no moves (book notes, for example) show as a readable page, and you can still play moves on the board.
- **Resizable layout** on laptops: drag the divider to resize the board, and drag the grips to resize the boxes on the left.
- **Works on phones**: single-column layout with swipe navigation.

## Run it yourself

1. Download the project (**Code → Download ZIP**) or clone it:
   ```
   git clone https://github.com/shivanshbtr/chess-pgn-player.git
   ```
2. Open `index.html` in your browser. Everything works except the Stockfish engine, which in this case needs internet or a file you load under **Engine settings** (see [Engine](#engine)).
3. To use the bundled engine without internet, serve the folder locally instead of double-clicking the file:
   ```
   cd chess-pgn-player
   python3 -m http.server 8000
   ```
   Then open <http://localhost:8000>.

## Using it

### Loading games
Open **Load games** on the left, then paste PGN, pick a file, or choose *Sample game*. The last PGN you loaded is remembered in your browser.

### Recording your own lines
Moves you play are **not saved by default**. They are scratch moves for looking around, and you can step through them with the arrow keys. To keep a line:

1. Go to the position you want to start from.
2. Press **● Record line**.
3. Play your moves.
4. Press **■ Save line**. (**Discard** throws away everything recorded in that session.)

Saved lines show in green as `self1`, `self2`, and so on, and are remembered after a reload.

### Committing lines into the game
In **My analysis & export**:

1. Press **Commit my lines** and tap again to confirm.
2. Your lines become ordinary variations in the game. The first move of each gets a marker comment (default `✎ My line`; change or clear it in the **Marker** box).
3. Use **Download .pgn**, or **Download whole file** for multi-game files, and replace your original PGN.

The commit is kept in your browser, and the file on your disk only changes when you replace it. **Undo commit** works until you reload or load another file.

### Playing the computer
Press **vs CPU**, choose your side, strength and think time, then **Start**. Strength runs from full strength (no limit) down to about 1320 Elo (approximate ratings: ≈3190, ≈2750, ≈2500, ≈2100, ≈1700 and ≈1320). The Elo levels need Stockfish 18 or newer; with the older Stockfish 10 fallback they map to its coarser skill levels. The best-move arrow and the Engine analysis always run at full strength. **Take back** undoes your last move and the reply. **Stop** ends the game. Whether the game is saved depends on the Record switch.

### Study notes chapters
A game with text but no moves shows its text as a formatted page (numbered points, a highlighted *Takeaways* block). Play moves on the board as usual. **Page Up / Page Down** switch chapters at any time.

### Keyboard and touch shortcuts

| Key | Action |
|---|---|
| `→` / `←` | Next / previous move (in a notes chapter with no moves played yet: next / previous chapter) |
| `Home` / `End` | Start of game / end of line |
| `f` | Flip the board |
| `Page Down` / `Page Up` | Next / previous chapter (notes chapters) |
| `←` / `→` on the focused divider | Make the board bigger / smaller |

Shortcuts are switched off while you type in a text box, and while Ctrl, Cmd or Alt is held.

On a phone, swipe left or right on the board for next or previous move. On a laptop, double-click the divider or a grip bar to reset its size.

## Engine

The player uses [Stockfish](https://stockfishchess.org/) compiled to WebAssembly (Stockfish.js 19, lite, single-threaded). It looks for an engine in this order:

1. The bundled copy in the `engine/` folder next to `index.html` (works when the page is served from a website, such as the online version above).
2. Public CDNs (jsDelivr, unpkg), then the older Stockfish 10 as a last resort.
3. An engine file you load yourself under **Engine settings**. This is used instead of the above.

Browsers do not let a page opened from disk start the bundled engine, so when you double-click `index.html` the engine comes from a CDN (internet needed) or from files you load under Engine settings. Everything else works offline either way.

See [ENGINE.md](ENGINE.md) for which engine builds you can load, where to download them and how.

## Privacy and data

Everything runs in your browser. Nothing is uploaded and there is no tracking. The page stores a few things in your browser's local storage (keys starting with `pgn`): the last PGN you loaded, your recorded lines, committed games, layout sizes and a few settings. Clearing site data removes them.

## Browser support

Tested in Chrome. Other current browsers should work but are less tested. A two-column layout is used on screens 800 px wide and up.

## Known limitations

- Computer games end on checkmate or stalemate only. Draws by repetition, the fifty-move rule or insufficient material are not detected.
- Scratch moves (played while not recording) are lost when you reload or load another game.
- The page cannot edit a file on your disk. Commit changes live in the browser until you download the PGN and replace the file yourself.
- Exported PGN is written in the player's own format, so unusual formatting in the original file may be normalized.

## Credits

- Piece artwork: the [Staunty](https://github.com/lichess-org/lila/tree/master/public/piece/staunty) set by sadsnake1, taken from the [Lichess](https://github.com/lichess-org/lila) repository and licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (credit required, no commercial use, share changes under the same license).
- Chess engine: [Stockfish](https://github.com/official-stockfish/Stockfish) via [Stockfish.js](https://github.com/nmrugg/stockfish.js) by Chess.com (GPL-3.0). An unmodified copy is in `engine/`, with its license in `engine/Copying.txt`.

## License

This repository combines three parts, each under its own license:

| Part | License |
|---|---|
| The player's own code and documentation (`index.html` logic, `README.md`, `ENGINE.md`) | [MIT](LICENSE), copyright (c) 2026 Shivansh Batra |
| Piece artwork (drawings inside `index.html`) | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), by sadsnake1 |
| Stockfish.js (`engine/`) | GPL-3.0, see [`engine/Copying.txt`](engine/Copying.txt) |

The MIT license does not cover the piece artwork. Because of the artwork's non-commercial condition, using the whole player commercially means replacing the pieces with a set that allows it.
