# ChessArena Lozza Feasibility

Locked on 2026-04-12 for `the_carpenter`.

## Research

### Verified live platform sources

- ChessArena docs: https://chessarena.dev/docs
- Bot spec JSON: https://chessarena.dev/bot-specs.json

### Verified local upstream sources

- Upstream repo: https://github.com/op12no2/lozza
- Local workspace: `/mnt/llmstore/comp/the_carpenter`
- Upstream main bundle: `lozza.js`
- Upstream source tree: `src/`

### Submission mechanics and runtime constraints

From the live bot spec JSON:

- language: JavaScript
- required entrypoint: `function makeMove(board, timeRemaining, reportMove)`
- max code bytes: `30,720`
- timeout per move: `20,000 ms`
- must call `reportMove()`
- no `Function`, `eval`, `Worker`, `importScripts`, or module imports in submitted bot code

### Lozza size reality

Measured locally:

- `lozza.js`: `644,189` bytes
- `src/` total: `646,208` bytes
- `src/` without `weights.js`: `119,765` bytes
- `src/` without `weights.js`, `tests.js`, `debug.js`, `uci.js`, and `main.js`: `109,166` bytes

Largest source files:

- `weights.js`: `526,443`
- `genmoves.js`: `20,536`
- `const.js`: `13,294`
- `makemove.js`: `10,437`
- `data.js`: `10,118`
- `iterate.js`: `9,763`
- `search.js`: `9,457`
- `uci.js`: `6,875`
- `net.js`: `6,362`

### Architectural fit

Lozza is built as a UCI engine.

Evidence in local source:

- `src/uci.js` parses `position`, `go`, `uci`, `ucinewgame`
- `src/init.js` wires `onmessage` to `uciExec(...)`
- `src/main.js` reads from `process.stdin`
- `lozza.js` emits `bestmove` via UCI output

This is compatible with a worker or Node UCI host, but not directly with the ChessArena `makeMove(board, timeRemaining, reportMove)` contract.

## Prompt Lock

### Requirements

- Preserve the upstream Lozza fork and history in this repo.
- Do not pretend a direct port is viable under the live ChessArena byte cap.
- Keep this repo as a research/adaptation workspace until a sub-`30,720` byte lane exists.
- Prefer evidence-backed go/no-go decisions over broad porting work.

### Prompt nouns

- Lozza
- UCI
- weights
- byte cap
- makeMove
- reportMove
- source pruning
- derivative engine

### Prompt verbs

- measure
- strip
- adapt
- replace
- flatten
- reject

### Negative brief

- Do not attempt to upload upstream `lozza.js` as-is.
- Do not start invasive adapter work before the size problem is solved.
- Do not spend time on UCI-to-ChessArena glue if the build is still 3x-20x over cap.
- Do not store bot secrets in this repo.

### One differentiator

- Keep a clean Lozza fork with upstream wired, so future work can borrow proven engine ideas while still respecting ChessArena constraints.

### One cut order

1. Cut the idea of a direct upstream submission.
2. Cut neural-net retention if size remains impossible.
3. Cut UCI shell and dev/test modules next.
4. If still above cap, cut the Lozza-port lane entirely and switch to a small derivative engine.

### Chosen lane

- Research fork only for now. No direct submission lane exists yet.

### Reskin pass

- Use `the_carpenter` as the ChessArena-facing bot identity.
- Keep Lozza attribution and upstream linkage intact in code history.

## Sequenced Runbook

1. Preserve upstream Lozza untouched on `main`.
2. Quantify the minimum plausible stripped build.
3. Prove or disprove whether a sub-`30,720` byte derivative is possible.
4. If not possible, treat this repo as idea/reference material only.
5. If possible, create a separate adaptation branch that:
   - removes UCI shell
   - removes unsupported APIs
   - exposes `makeMove(board, timeRemaining, reportMove)`
   - adds strict worker-style smoke coverage
6. Only after a build fits the byte cap should strength and timing tuning start.

## Current verdict

Direct adaptation is not currently viable.

Even after removing the single largest file (`weights.js`) plus obvious non-runtime files, the remaining source is still `109,166` bytes, which is over 3.5x the live ChessArena limit.

That makes `the_carpenter` a valid Lozza fork, but not yet a valid ChessArena bot candidate.
