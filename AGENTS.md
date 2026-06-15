# AGENTS.md

Three standalone HTML5 games for children (2–6 years old). Each file is fully self-contained — no build step, no server, no dependencies. Open directly in a browser.

## Files

| File | Purpose |
|---|---|
| `index.html` | Main menu — links to all three games. Shows author info. |
| `maze-kids.html` | 小小探險家走迷宮 — Drag/trace a dog through a DFS-generated maze to reach the star goal. No fail state. |
| `card-kids.html` | 動物記憶配對 — 4×3 memory card grid with animal emoji. Flip, match pairs, confetti on completion. |
| `music-kids.html` | 動物音樂敲敲樂 — 7-note colorful xylophone. Free play mode + challenge mode (bird plays sequence, child repeats). |

## Tech notes

- **Audio**: Web Audio API (oscillator-based, no external assets). AudioContext created on first user interaction.
- **Speech**: Web Speech API (`speechSynthesis`) for note names / praise in zh-TW.
- **Touch**: All games handle both mouse and touch events. Touch default prevented (`passive:false`, `e.preventDefault()`) to avoid scrolling.
- **Layout**: CSS `clamp()` for responsive sizing across desktop/tablet/phone. No external CSS framework.
- **Icons**: Emoji used for characters (animals, bird, star).
- **Author**: Footer on every page — 製作者：學號 81410220　姓名：李羽捷
- **Home button**: Every game page has a "回到首頁" button linking to `index.html`.

## Dev workflow

- No build, no test, no lint — open `.html` directly in browser.
- Use `npx serve .` or VS Code Live Server for local preview.
- Audio requires user gesture (click/tap) first — AudioContext resumes on first interaction.
