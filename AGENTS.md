# xiangqi

Browser Chinese chess (xiangqi) game, published via GitHub Pages.

- Everything lives in `index.html` (HTML, CSS, vanilla JS in one file). Keep it a single self-contained file: no build step, no framework, no server.
- Board coordinates: array of 90 cells, index = y*9 + x; red at the bottom (y 5–9), uppercase = red, lowercase = black.
- Rules live in `pseudo()` (per-piece moves) and `legal()` (filters moves that leave own king in check, including the flying-general rule).
- AI: alpha-beta in `search()` / `bestMove()`; difficulty = search depth 2/3/4. Keep a move under ~1 s on a phone.
- Fonts load from Google Fonts; do not bundle font files (license handling deferred). Offline falls back to system fonts.
- UI text is Traditional Chinese.
