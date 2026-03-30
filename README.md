# ⚔ Goblynz Puzzle Quest

A browser-based sliding tile puzzle game built for the [Goblynz NFT](https://x.com/GoblynzNFT) community. Fully self-contained — no dependencies, no server, no install required. Just open the HTML file and play.

[![Discord](https://img.shields.io/badge/Discord-Join%20Goblynz-7289da?logo=discord&logoColor=white)](https://discord.gg/goblynz)
[![Twitter](https://img.shields.io/badge/Twitter-%40GoblynzNFT-1DA1F2?logo=twitter&logoColor=white)](https://x.com/GoblynzNFT)

---

## 🎮 Features

- **3 Goblynz scenes** to choose as your puzzle image
- **Easy mode** — 3×3 grid (8 tiles)
- **Hard mode** — 4×4 grid (15 tiles)
- **Live HUD** — move counter, timer, and solved tile count
- **Sound effects** — tile slide, correct placement chime, shuffle rattle, and victory fanfare
- **Mute toggle** — one click to silence all audio
- **Victory screen** — confetti, stats summary, and full image reveal
- **Solvability guarantee** — every shuffle is mathematically solvable
- **Reference image** — shown beside the board so you always know what you're building
- **Fully offline** — all images and sounds are embedded as base64 inside the HTML file

---

## 🚀 How to Play

1. Download `goblynz_puzzle.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)
3. Pick a scene, choose your difficulty, and hit **Begin Quest**
4. Click any tile **adjacent to the empty space** to slide it in
5. Solve the puzzle to trigger the victory screen 🏆

> **Tip:** Green-glowing tiles are already in the correct position. Use the reference image on the right if you get lost.

---

## 🌐 Hosting & Sharing

The game is a single HTML file with everything baked in, so sharing is easy.

### Option 1 — GitHub Pages (free, permanent link)
1. Create a new GitHub repository
2. Upload `goblynz_puzzle.html` and rename it to `index.html`
3. Go to **Settings → Pages** and set the source branch to `main`
4. Your link: `https://yourusername.github.io/your-repo-name`

### Option 2 — Netlify Drop (instant, no account needed)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop `goblynz_puzzle.html` (renamed to `index.html`)
3. Get a shareable link instantly (e.g. `https://random-name.netlify.app`)

### Option 3 — Direct file share
Send the `.html` file directly via Discord, email, or any file transfer. Recipients open it in their browser — no internet connection required once they have the file.

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, CSS Grid, keyframe animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Fonts | Google Fonts — *Cinzel Decorative*, *Uncial Antiqua* |
| Images | Base64-embedded JPEG (no external requests) |
| Audio | Base64-embedded WAV via Web Audio API (`Audio` clone pattern) |

No frameworks. No build tools. No npm. One file.

---

## 🎵 Sound Effects

All sounds are procedurally generated in Python using pure math (sine waves, noise, envelopes) and embedded directly in the file.

| Sound | Trigger |
|---|---|
| Swoosh | Tile slides into empty space |
| Chime | Tile lands in its correct position |
| Rattle | Shuffle button pressed |
| Fanfare | Puzzle solved — victory! |

All sounds respect the **🔊 / 🔇 mute toggle** in the header.

---

## 🧩 Puzzle Logic

The puzzle uses the classic **15-puzzle** (or 8-puzzle in Easy mode) sliding tile algorithm:

- Tiles are stored as a flat array; the empty slot is represented as `-1`
- On shuffle, **Fisher-Yates** randomisation is applied
- Solvability is checked via **inversion count parity** — if unsolvable, two non-empty tiles are swapped to fix parity
- A tile can only move if it is directly adjacent (up/down/left/right) to the empty space
- Win condition: every tile index matches its array position

---

## 📁 File Structure

```
goblynz_puzzle.html   ← The entire game (HTML + CSS + JS + images + audio)
README.md             ← This file
```

---

## 🤝 Community

| Platform | Link |
|---|---|
| 𝕏 (Twitter) | [@GoblynzNFT](https://x.com/GoblynzNFT) |
| Discord | [discord.gg/goblynz](https://discord.gg/goblynz) |

---

*Built with 💚 for the Goblynz community.*
