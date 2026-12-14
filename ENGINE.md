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
| **Leela Chess Zero (Lc0)** | Not directly. Browser ports exist, but they run neural networks with TensorFlow.js or ONNX Runtime and load separate network weight files, so they are not drop-in engine files. |
| **AlphaZero** | No. DeepMind never released it. Lc0 is the open-source project inspired by it. |
| **Deep Blue** | No. It was IBM hardware from 1997 and has no software release. |
| **Komodo, Fritz, Houdini, Rybka** | No. They are commercial desktop programs, and to my knowledge none ships as a browser build. |
| **Fairy-Stockfish** | Not tested. A WebAssembly port exists (`fairy-stockfish-nnue.wasm`, used by pychess.org), but it is packaged differently and is aimed at chess variants. |
| **Lichess `stockfish.wasm`** | No. It is multi-threaded and needs special server headers. |

If you find another browser engine that loads and plays, it would most likely be another Emscripten build of a UCI engine, like Stockfish.js. Try it through **Engine settings**: if it cannot start, the player says so.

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

These are not built yet. They are notes on how support could be added later.

Lc0 is a neural-network engine. It needs a network file and usually a GPU, so it cannot be loaded through **Engine settings** like Stockfish. The player talks to engines in plain UCI text, so there are three possible routes:

1. **Connect to an engine running on your own computer (preferred).** You run the real Lc0 with your own network file, and a small helper script passes the UCI text between it and the page over a local connection. The player would get an "External engine (local)" option next to **Load engine file(s)**.
   - Lc0 would play at full strength, and Maia networks would give human-like opponents at set Elo levels.
   - The same option would work for any desktop UCI engine, including Komodo, Houdini and Rybka.
   - It needs a one-time setup on each machine (install the engine and a network, run the helper). It would not work from a phone, and some browsers may ask permission or block connections to your own computer.
2. **Run Lc0 fully inside the browser.** This means writing the board encoding, move decoding and search, then running a converted network with ONNX Runtime Web (WebGPU if available). It would be weaker and slower than the real Lc0, and network files are tens of MB, so they would stay out of the repository.
3. **Use an old browser port such as lc0-js.** It dates from 2018, is built on TensorFlow.js and is unmaintained, so it is not recommended.

Changes needed for Lc0 in the player:
- Lc0 has no Stockfish-style Skill Level, so **vs CPU** strength would use a node limit instead.
- The **Depth** setting would become a time or node limit.

## Licenses

Stockfish and Stockfish.js are licensed under GPL-3.0. Other engines have their own licenses, so check them before sharing a copy.
