# Engines

The player runs a chess engine **inside your browser**. By default it uses the Stockfish.js 19 lite files bundled in the `engine/` folder (with the same files on public CDNs as a fallback). This page explains which other engines you can load yourself, where to get them, and how.

## How to load an engine

1. Open **Engine settings** on the left side of the player.
2. Press **Load engine file(s)** and select the engine's `.js` file. If the engine also has a `.wasm` file, select **both together** (Ctrl-click, or Cmd-click on a Mac).
3. The engine is used for **Engine**, **Best move** and **vs CPU**. The panel shows which file is in use.
4. **Use online engine** switches back to the default.

Your files are stored in your browser, so you only load them once. Very large engines (30 MB and up) can take a minute or more to start, and phones often cannot run them.

## What works

A web page can only run engines built for browsers (JavaScript or WebAssembly) that accept UCI commands from a web worker, packaged like Stockfish.js. Desktop programs (`.exe`, Linux or Mac binaries) cannot be loaded by any web page.

Tested in desktop Chrome by loading the files through **Engine settings** and playing a move against them in **vs CPU**:

| Build | Files | Size | Result |
|---|---|---|---|
| Stockfish.js 19 **lite-single** | `stockfish-19-lite-single.js` + `.wasm` | about 1.9 MB | Works. This is the bundled default. |
| Stockfish.js 18 lite-single | `stockfish-18-lite-single.js` + `.wasm` | about 7.3 MB | Works |
| Stockfish.js 17.1 lite-single | `stockfish-17.1-lite-single-03e3232.js` + `.wasm` | about 7 MB | Works |
| Stockfish.js 16 single | `stockfish-nnue-16-single.js` + `.wasm` | under 1 MB | Works (strength not measured) |
| Stockfish.js 19 full **single** | `stockfish-19-single.js` + `.wasm` | about 99 MB | Works, and is the strongest option. Slow to load, desktop only. Too big for a Git repository. |
| Stockfish.js 19 asm.js | `stockfish-19-asm.js` (one file) | about 3.1 MB | Works, but slower |
| Stockfish 10 asm.js | `stockfish.asm.js` (one file) | about 1 MB | Works, but much weaker. This is the last-resort fallback. |
| Stockfish.js 19 **not single** | `stockfish-19-lite.js` + `.wasm`, `stockfish-19.js` + `.wasm` | – | **Does not work.** These are multi-threaded builds that need special server headers. GitHub Pages cannot send those headers on its own, and this player does not use the service-worker workaround for it. |

**Rule of thumb:** pick a file with `single` in its name (or an `asm` file), and load the `.js` and `.wasm` with matching names together.

## Other engines

| Engine | Can it be loaded? |
|---|---|
| **Stockfish** | Yes, through Stockfish.js (see above). |
| **Leela Chess Zero (Lc0)** | Not yet. Browser ports exist, but they run neural networks with TensorFlow.js or ONNX Runtime and load separate network weight files, so they are not drop-in engine files. Support is planned, see [Future ideas](#future-ideas-leela-chess-zero-lc0-and-desktop-engines). |
| **AlphaZero** | No. DeepMind never released it. Lc0 is the open-source project inspired by it. |
| **Deep Blue** | No. It was IBM hardware from 1997 and has no software release. |
| **Komodo, Fritz, Houdini, Rybka** | No. They are commercial desktop programs, and to my knowledge none ships as a browser build. |
| **Fairy-Stockfish** | Not tested. A WebAssembly port exists (`fairy-stockfish-nnue.wasm`, used by pychess.org), but it is packaged differently and is aimed at chess variants. |
| **Lichess `stockfish.wasm`** | No. It is multi-threaded and needs special server headers. |

If you find another browser engine that loads and plays, it would most likely be another Emscripten build of a UCI engine, like Stockfish.js. Try it through **Engine settings**: if it cannot start, the player says so.

## Maia (human-like opponent)

Human-like engines: currently only **Maia** (Maia3 models) is supported; others may be added later. Engine settings shows it on its own line, `Human engine: Maia (file name)`, below the Stockfish line.

Maia is a neural network trained on human games. It predicts the move a player of a given rating would choose, instead of searching for the best move, so it makes human-like mistakes. It is not a UCI engine, so the player runs it separately from Stockfish.

1. Download a **Maia3 `.onnx` model** yourself from either Hugging Face page below. It is **not** part of this project. Pick one file, whichever suits you:
   - [cemoss17/maia3-onnx](https://huggingface.co/cemoss17/maia3-onnx) (the files used by the maia3-js package; 5M, 23M and 79M sizes). The player was tested most with these.
   - [bqrio/maia3-onnx](https://huggingface.co/bqrio/maia3-onnx) (fp16 and fp32 exports of the 3M, 5M, 23M and 79M sizes; the fp16 files are about half the size, for example the 5M is 10.8 MB, the 23M 45.8 MB and the 79M 156 MB). Open the page, go to **Files**, and download one `.onnx` file. There is also `maia3-79m.fp16.history.onnx`, which uses your real move history.

   Larger models are slower, especially on phones. If you are unsure, start with a 5M file.
2. Open **Engine settings → Load engine file(s)** and pick the `.onnx` file. It is stored in your browser.
3. In **vs CPU**, set **Opponent** to *Maia (human-like)*, then choose a rating and a style. *Varied* samples among likely moves; *Most likely move* always plays the top one.

4. **Human moves on the board:** press **Human** (next to *Best move*). Teal arrows show the three moves people at the chosen rating play most often, with their percentages, and the line below the slider lists them. Drag the **rating slider** (800 to 2600) to see how the choices change. When a game opens, the slider starts at the PGN's `WhiteElo` or `BlackElo` of the side to move (rounded to 100), otherwise at the last rating you set. Stockfish's purple best-move arrow stays on top.

Notes:
- Supported input layouts, detected automatically from the file: the maia3-js layout (`tokens`, `self_elo`, `oppo_elo`), and the bqrio layouts (`tokens`, `elo_self`, `elo_oppo`, with or without a `history` input). The plain bqrio files ignore your move history (they only look at the current board); the history file uses it. Other `.onnx` files are rejected. The bqrio layouts have been confirmed working with real bqrio files in a browser.
- The model runs with ONNX Runtime Web (single-threaded WebAssembly), loaded from a CDN or from an `engine/ort/` folder next to the page if you place the runtime files there (`ort.wasm.min.js`, `ort-wasm-simd-threaded.mjs` and `.wasm`). The first start needs one of those.
- The maia3-js files and `maia3-79m.fp16.history.onnx` use your last eight moves as context. Rating range in the menu is 800 to 2600.
- **License:** the Maia3 weights are published under AGPL-3.0, separate from this project's MIT license. Check the model page for the current terms before redistributing a model.
- Not tested on a real phone or in browsers other than Chromium-based ones.

## Where to get the files

Stockfish.js is published as the npm package [`stockfish`](https://www.npmjs.com/package/stockfish) (source: [nmrugg/stockfish.js](https://github.com/nmrugg/stockfish.js)).

- **Download directly** (Stockfish.js 19.0.1):
  - [`stockfish-19-lite-single.js`](https://cdn.jsdelivr.net/npm/stockfish@19.0.1/bin/stockfish-19-lite-single.js) and [`.wasm`](https://cdn.jsdelivr.net/npm/stockfish@19.0.1/bin/stockfish-19-lite-single.wasm)
  - [`stockfish-19-single.js`](https://cdn.jsdelivr.net/npm/stockfish@19.0.1/bin/stockfish-19-single.js) and [`.wasm`](https://cdn.jsdelivr.net/npm/stockfish@19.0.1/bin/stockfish-19-single.wasm) (full strength, 99 MB)
- **Or with npm**, which also works if a CDN refuses the large file:
  ```
  npm pack stockfish@19.0.1
  ```
  Unpack the downloaded `.tgz` and look in its `package/bin/` folder. Older versions keep their files in `src/` instead.
- **Older versions:** change the version number, for example `stockfish@18.0.5`, `stockfish@17.1.0` or `stockfish@10.0.2`.

## If an engine will not start

- Select the `.js` and `.wasm` files **together**, and make sure the names match.
- Use a `single` or `asm` build, not the multi-threaded ones.
- Try a lite build first. Very large files can take a minute or more, and some browsers cannot store them for next time. The player then shows a note, and you need to load the files again after a reload.

## Future ideas: Leela Chess Zero (Lc0) and desktop engines

These are **not built yet**. They are notes on how support could be added later.

Lc0 is a neural-network engine. It needs a network file and usually a GPU, so it cannot be loaded through **Engine settings** like Stockfish. The player talks to engines in plain UCI text, so there are two realistic routes.

### 1. Lc0 networks running inside the browser

Recent Lc0 releases (0.31 and newer) can run both the older networks and the newer transformer-based ones (BT3 and BT4) through their ONNX backend, and Lc0's own `leela2onnx` tool converts a network file to ONNX. Other projects already run converted Lc0 networks in the browser with ONNX Runtime Web (WebGPU when available, WebAssembly otherwise). The player already uses the same runtime for Maia, so the plan would be:

1. **Network only.** Load a converted `.onnx` Lc0 network under **Engine settings** and show its best move and evaluation for the current position, in the same way as the Maia support.
2. **Add a search.** Write a small tree search (PUCT, as in Lc0) behind a UCI-style adapter, so that **Engine**, **Best move** and **vs CPU** can use Lc0 as an alternative to Stockfish.

What to expect:
- A search running in one browser tab looks at far fewer positions than desktop Lc0, so it would usually be weaker than Stockfish and much weaker than the real Lc0 on a GPU.
- The newest networks can be hundreds of MB and need a strong GPU. Small and medium networks are the practical choice in a browser.
- Network files would not be part of this project. You would download and convert one yourself, and check its license.
- Lc0 has no Stockfish-style Skill Level or Elo limit, so **vs CPU** strength would use a time or node limit, and the **Depth** setting would become a time or node limit.

### 2. Connect to an engine running on your own computer

You run the real Lc0 (or any desktop UCI engine) with your own files, and a small helper script passes the UCI text between it and the page over a local connection. The player would get an "External engine (local)" option next to **Load engine file(s)**.
- Lc0 would play at full strength, and Maia networks would give human-like opponents at set Elo levels.
- The same option would work for other desktop UCI engines, such as Komodo, Houdini or Rodent IV.
- It needs a one-time setup on each machine (install the engine and a network, run the helper). It would not work from a phone, and some browsers may ask permission or block connections to your own computer.

### Not recommended

Old browser ports such as lc0-js date from 2018, are built on TensorFlow.js and are unmaintained.

### Other ideas

- Stockfish could check Maia's moves and reject clear blunders.
- Analysis could mark positions where the move people play most often is clearly worse than the best one.
- A "guess the move" trainer based on the Human percentages.

## Licenses

Stockfish and Stockfish.js are licensed under GPL-3.0. Other engines have their own licenses, so check them before sharing a copy.
