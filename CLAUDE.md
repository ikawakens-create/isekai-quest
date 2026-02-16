# CLAUDE.md — isekai-quest

## Project Overview

**ココミのいせかい・けいさんクエスト** (Kokomi's Isekai Calculation Quest) — an educational math game for children, built as a single-file HTML5 application. Version 20.1 (バトル強化版 / Battle Enhanced Edition).

- **Language:** Pure HTML5 / CSS3 / vanilla JavaScript (ES6+)
- **UI Language:** Japanese
- **Platform:** Web browser (mobile-optimized, max 480×850px)
- **No external dependencies, no build system, no backend**

## Repository Structure

```
isekai-quest/
├── CLAUDE.md        # This file
├── README.md        # Minimal project readme
└── index.html       # Entire application (~594 lines)
```

All game logic, styles, data, and UI live in `index.html`. There is no `package.json`, no bundler, no test framework, and no CI/CD configuration.

## How to Run

Open `index.html` in any modern web browser. No server, build step, or installation required. Works offline.

## Architecture

The application is organized into three main JavaScript objects inside `index.html`:

### `GameData` — Static game content
- `mapPixel` — Player sprite
- `pets` — 3 pet types × 4 evolution levels
- `monsters` — 16 monster definitions with rarity
- `gacha` — 8 gacha items with rank/rate
- `items` — 9 items with stats and prices
- `worlds` — 13 worlds, each with background, NPC, math problem type, and map coordinates
- `chars` — 2 playable characters (こころ / みのり)

### `Sound` — Procedural audio
- Uses Web Audio API for all sound effects (no audio files)
- Effects: `ok`, `atk`, `hit`, `win`, `spin`, `alert`, `cutin`, `rainbow`

### `GameApp` — Game state and logic
- Manages user data (gold, cleared stages, inventory, equipment, login tracking, pet state)
- Handles all screen rendering: title, map, battle, gacha, codex, shop, equipment, results
- Persists state to `localStorage` under key `'kokomi_v20_1'`

## Game Screens / UI States

| Screen | Purpose |
|--------|---------|
| Title | Character selection |
| Map | World/stage selection |
| Battle | Math questions with combat UI |
| Gacha | Random item collection (300G per pull) |
| Codex (図鑑) | Monster encyclopedia |
| Equipment | Equip weapons/armor/helmets/shields |
| Shop | Buy items with gold |
| Results | Victory/stage clear |

## Math Problem Types by World

| World | Theme | Math Concept |
|-------|-------|-------------|
| w1 桃太郎 | Counting | Count emojis |
| w2 浦島 | Sequences | Find missing number |
| w3 さるかに | Comparison | Pick larger number |
| w4 かぐや | Complements | Numbers that sum to 10 |
| w5 カズモン | Addition | Basic addition |
| w6 ぷに | Subtraction | Basic subtraction |
| w7 海賊 | Word problems | Shopping scenarios |
| w8 スパイ | Memory | Flash memorization |
| w9 鬼滅 | Borrowing | Subtraction with borrowing |
| w10 探偵 | Patterns | Number patterns |
| w11 未来 | Algebra | Solve for x |
| w12 マリオ | Carrying | Addition with carrying |
| w13 魔王 | Final boss | Mixed concepts |

## Key Conventions

### Code Style
- **Object-oriented pattern** — `GameData`, `Sound`, `GameApp` are plain objects with methods
- **camelCase** for JavaScript identifiers
- **CSS custom properties** for theming (`--primary`, `--accent`, `--bg`, etc.)
- **Abbreviated variable names** in tight loops (e.g., `h`, `o`, `g`, `c`)
- **Section comments in Japanese** mark major code blocks (e.g., `// --- 基本設定 ---`)
- **Event handlers** are inline `onclick` attributes in rendered HTML strings

### Data Persistence
- All game state saved to `localStorage` as JSON under key `'kokomi_v20_1'`
- Auto-saves after every significant action
- If changing the storage schema, update the storage key version suffix

### Image Assets
Images are referenced but not stored in the repo. The app uses SVG fallback placeholders when images are missing (displays filename in a gray box). Referenced images include:
- `party_mini.png`, `pet_*.png`, `m*.png` (sprites)
- `bg_w*.png`, `npc_w*.png` (world backgrounds/NPCs)
- `cutin_kokoro.png`, `cutin_minori.png` (character cut-ins)
- `world_map.png`, `effect_hit.png`

### CSS Animations
Key animations defined: `hop`, `float`, `popUp`, `critAnim`, `flashRed`, `enemyAtk`

### Color Palette (CSS variables)
- `--primary`: #f1c40f (yellow)
- `--accent`: #e67e22 (orange)
- `--bg`: #2c3e50 (dark blue-gray)
- `--text`: #ecf0f1 (light)
- `--good`: #2ecc71 (green)
- `--bad`: #e74c3c (red)
- `--gold`: #ffd700

## Development Guidelines

1. **Keep it single-file.** All code belongs in `index.html`. Do not extract files unless explicitly requested.
2. **No build tools.** Do not add package.json, bundlers, or transpilers.
3. **Preserve the Japanese UI.** All user-facing text is in Japanese. Comments marking sections are also in Japanese.
4. **Test by opening in a browser.** There is no automated test suite. Verify changes manually.
5. **Bump the version** in the title/header when making significant changes (currently v20.1).
6. **Update the localStorage key** if the save data schema changes to avoid corrupting existing saves.
7. **Maintain mobile-first design.** The game targets 480×850px viewports.
8. **Use procedural audio.** Sound effects are generated via Web Audio API — do not add audio file dependencies.

## Browser Requirements

- ES6 JavaScript
- CSS3 flexbox + custom properties
- Web Audio API
- localStorage API
