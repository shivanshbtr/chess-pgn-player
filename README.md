# Chess PGN Player

A single-file chess PGN viewer and study tool. Open it in any modern browser: no build step, no account, nothing to install.

**[Open the player online](https://shivanshbtr.github.io/chess-pgn-player/)**

![Chess PGN Player screenshot](docs/screenshot.png)

## Features

- **Load games** by pasting PGN, opening a `.pgn` file, or trying the built-in sample. Multi-game files get a game picker.
- **Step through moves** with variations, comments and annotation symbols in a clickable move list.
- **Analyse with Stockfish** (runs in your browser): live evaluation, best-move hints and arrows. Under Engine settings, **Lines** shows the top 1, 2 or 3 moves with their evaluations (default 1; more lines take longer to calculate). With more than one line, the **Best move** button becomes **Best moves** and draws one arrow per line, numbered 1, 2 and 3 to match the list.
- **Play against the computer** from any position, as White or Black, with adjustable strength and think time.
- **Human-like play (optional)**: load a Maia model you download yourself to play a human-like opponent at a chosen rating, and to see the moves people at that rating play most often (see [Engine](#engine)).
- **Record your own lines** with a switch, so only the lines you want are saved.
- **Commit** your recorded lines into the game as ordinary variations, with an optional marker comment, then download the updated PGN.
- **Study notes mode**: chapters that have text but no moves (book notes, for example) show as a readable page, and you can still play moves on the board.
- **Resizable layout** on laptops: drag the divider to resize the board, and drag the grips to resize the boxes on the left.
- **Works on phones**: single-column layout with swipe navigation.
- **Draw arrows and circles** on the board, as on Lichess.
- **Set up any position**: paste a FEN or place pieces on the board, then analyse or play from there.
- **Draw detection** in games against the computer: threefold repetition, the fifty-move rule and insufficient material.
- **Open a PGN and save straight back into the same file** (Chrome and Edge on a computer).
- **Install it as an app** on a computer or an Android phone. It then opens offline, with the engine included. On a computer (Chrome or Edge), the installed app can also open `.pgn` files straight from your file manager.
- **Move sounds**: short, dull wooden knocks for moves, captures, castling, check and promotion, with a mute button and a choice of three styles (Modern, Soft, Classic beeps) in the shortcut guide. The sounds are generated in the browser, so there are no audio files.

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

## Install as an app

The player is a progressive web app. When you open the online version in Chrome or Edge (computer) or Chrome (Android), an **Install** button appears at the top right, or use the browser's own install option in the address bar or menu. The installed app opens in its own window and works without internet, because the page and the engine are stored on your device. It updates itself the next time you open it while online.

### Opening .pgn files with the installed app
In Chrome or Edge on a computer, the installed app registers itself as a handler for `.pgn` files. Right-click a `.pgn` file and choose **Open with → PGN Player**. To make it the default, use your system's usual *Open with* dialog and choose *Always* (on Windows: **Open with → Choose another app → PGN Player → Always**). The first time, the browser may ask you to allow the app to open `.pgn` files.

- The file opens in the player and stays linked, so **Save to file** works as described below. Selecting several `.pgn` files at once opens them together as one list of games, without that link.
- If you installed the app before this feature existed, uninstall it and install it again once so the browser registers the file type.
- This works only in Chrome and Edge on a computer. Android, Firefox and Safari cannot open files with an installed web app, so use **Load games** there.

## Using it

### Loading games
Open **Load games** on the left, then paste PGN, pick a file, or choose *Sample game*. The last PGN you loaded is remembered in your browser.

### Opening a file you can save back into
In Chrome and Edge on a computer, **Load games → Open file (can save back)** keeps a link to the file you pick. After you commit your lines, **My analysis & export → Save to file** writes all the games back into that same file. It asks you to confirm, and warns you if the file changed on disk since you opened it. **Download original** gives you a backup copy of what you opened. Saving rewrites the whole file in the player's own format. Other browsers use the normal **Open .pgn file** button and the download buttons instead.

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
Press **vs CPU**, choose your side, strength and think time, then **Start**. Strength runs from full strength (no limit) down to about 1320 Elo (approximate ratings: ≈3190, ≈2750, ≈2500, ≈2100, ≈1700 and ≈1320). The Elo levels need Stockfish 18 or newer; with the older Stockfish 10 fallback they map to its coarser skill levels. The best-move arrow and the Engine analysis always run at full strength. **Take back** undoes your last move and the reply. **Stop** ends the game. The game ends automatically on checkmate, stalemate, threefold repetition, the fifty-move rule or insufficient material. Whether the game is saved depends on the Record switch.

### Setting up a position
Press **Setup**. Paste a FEN and press **Load FEN**, or click a piece in the palette and then click squares on the board (click the same piece again on a square to remove it). Choose the side to move and the castling rights. You can type your own title in the **Name** box (the default is "Custom position – set up on the board"), then press **Analyse / play from here**. The position becomes a new game that you can analyse, play against the computer from, record lines in and download. **Back to where I was** resets the board to the position you were looking at. Positions you set up last only for the current session, so use **Download .pgn** to keep one.

### Drawing arrows and circles
Right-click a square for a circle, or right-drag for an arrow. Hold Shift for red, Ctrl for blue or Alt for yellow. On a touch screen, long-press a square and drag. Drawing the same shape again removes it, Esc or a left-click on the board clears them all.

### Study notes chapters
A game with text but no moves shows its text as a formatted page (numbered points, a highlighted *Takeaways* block). Play moves on the board as usual. **Page Up / Page Down** switch chapters at any time.

### Keyboard and touch shortcuts

| Key | Action |
|---|---|
| `→` / `←` | Next / previous move (in a notes chapter with no moves played yet: next / previous chapter) |
| `Home` / `End` | Start of game / end of line |
| `f` | Flip the board |
| `Page Down` / `Page Up` | Next / previous chapter (notes chapters) |
| `?` | Show or hide the shortcut guide |
| `Esc` | Close the guide, or clear the arrows and circles you drew |
| Right-click / right-drag | Circle a square / draw an arrow (Shift red, Ctrl blue, Alt yellow) |
| `←` / `→` on the focused divider | Make the board bigger / smaller |

Shortcuts are switched off while you type in a text box, and while Ctrl, Cmd or Alt is held.

On a phone, swipe left or right on the board for next or previous move, and long-press then drag to draw an arrow. On a laptop, double-click the divider or a grip bar to reset its size.

## Engine

The player uses [Stockfish](https://stockfishchess.org/) compiled to WebAssembly (Stockfish.js 19, lite, single-threaded). It looks for an engine in this order:

1. The bundled copy in the `engine/` folder next to `index.html` (works when the page is served from a website, such as the online version above).
2. Public CDNs (jsDelivr, unpkg), then the older Stockfish 10 as a last resort.
3. An engine file you load yourself under **Engine settings**. This is used instead of the above.

Browsers do not let a page opened from disk start the bundled engine, so when you double-click `index.html` the engine comes from a CDN (internet needed) or from files you load under Engine settings. Everything else works offline either way.

See [ENGINE.md](ENGINE.md) for which engine builds you can load, where to download them and how. Ideas for adding Lc0 and desktop engines are listed there too, under *Future ideas*.

**Human-like opponent (Maia, optional).** Under **Engine settings**, load a Maia3 `.onnx` model file. **vs CPU** then offers *Maia (human-like)* with a rating from 800 to 2600. The **Human** button shows the moves people at a chosen rating play most often as teal arrows, with a rating slider. The model is not included in this project; see [ENGINE.md](ENGINE.md#maia-human-like-opponent) for the two Hugging Face pages to download it from, and its license.

## Privacy and data

Everything runs in your browser. Nothing is uploaded and there is no tracking. The page stores a few things in your browser's local storage (keys starting with `pgn`): the last PGN you loaded, your recorded lines, committed games, layout sizes and a few settings. Clearing site data removes them.

## Browser support

Tested in Chrome. Other current browsers should work but are less tested. A two-column layout is used on screens 800 px wide and up. Installing as an app works in Chrome and Edge on a computer and in Chrome on Android.

## Known limitations

- Draw detection applies to games against the computer. Insufficient material means the cases where checkmate is impossible (king against king, king and one minor piece against king, and bishops that all stand on one colour).
- Positions you set up and arrows you draw are not remembered after a reload.
- Saving straight back into a file, and opening `.pgn` files from your file manager with the installed app, work in Chrome and Edge on a computer. Elsewhere, use **Load games** and the download buttons.
- Scratch moves (played while not recording) are lost when you reload or load another game.
- The page cannot edit a file on your disk. Commit changes live in the browser until you download the PGN and replace the file yourself.
- Exported PGN is written in the player's own format, so unusual formatting in the original file may be normalized.

## Credits

- Piece artwork: the [Staunty](https://github.com/lichess-org/lila/tree/master/public/piece/staunty) set by sadsnake1, taken from the [Lichess](https://github.com/lichess-org/lila) repository and licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (credit required, no commercial use, share changes under the same license).
- Maia support follows the encoding documented by [maia3-js](https://www.npmjs.com/package/maia3-js) (MIT) and uses [ONNX Runtime Web](https://onnxruntime.ai/) (MIT), loaded from a CDN. Maia models are not distributed here.
- Chess engine: [Stockfish](https://github.com/official-stockfish/Stockfish) via [Stockfish.js](https://github.com/nmrugg/stockfish.js) by Chess.com (GPL-3.0). An unmodified copy is in `engine/`, with its license in `engine/Copying.txt`.

## License

This repository combines three parts, each under its own license:

| Part | License |
|---|---|
| The player's own code, app icons and documentation (`index.html` logic, `sw.js`, `icons/`, `README.md`, `ENGINE.md`) | [MIT](LICENSE), copyright (c) 2026 Shivansh Batra |
| Piece artwork (drawings inside `index.html`) | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), by sadsnake1 |
| Stockfish.js (`engine/`) | GPL-3.0, see [`engine/Copying.txt`](engine/Copying.txt) |

The MIT license does not cover the piece artwork. Because of the artwork's non-commercial condition, using the whole player commercially means replacing the pieces with a set that allows it.
