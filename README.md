<div align="center">
  <img src="src/assets/images/heart_to_heart_banner_1797207465272.jpg" alt="Heart to Heart Banner" width="100%" />
</div>

<br />

<div align="center">
  <img src="src/assets/images/heart_to_heart_icon_1797207464925.jpg" alt="Heart to Heart 3D Icon" width="120" />

  <h1>Heart to Heart</h1>

  <p>
    <strong>A romantic turn-based couples quiz game with masked 3D cards, four interactive question types, bilingual English &amp; Arabic support, and celebratory particle effects.</strong>
  </p>

  <p>
    <a href="https://with-the-missus.ai.studio">
      <img src="https://img.shields.io/badge/Live%20App-with--the--missus.ai.studio-ff4d6d?style=for-the-badge&logoColor=white" alt="Play Live at with-the-missus.ai.studio" />
    </a>
    <img src="https://img.shields.io/badge/Languages-English%20%7C%20العربية-e8b923?style=for-the-badge" alt="Bilingual English and Arabic" />
    <img src="https://img.shields.io/badge/Built%20With-Vite%20%2B%20TypeScript-c1121f?style=for-the-badge" alt="Built with Vite and TypeScript" />
  </p>

  <p>
    <strong>Live Deployment:</strong> <a href="https://with-the-missus.ai.studio">https://with-the-missus.ai.studio</a>
  </p>
</div>

---

## ✨ Features

- **Masked 3D Card Board**: A 12-card interactive board featuring 3D hover tilt, metallic shimmer, smooth flip animations, and player-colored collected slots.
- **288 Bilingual Prompts (English & Arabic)**: Full `EN` (`LTR`) and `AR` (`RTL`) localization with dedicated typography (`Playfair Display` / `Poppins` and `Cairo`).
- **Four Interactive Question Types**:
  - 🎤 **How Well Do You Know Me?** — Answer aloud about your partner while they confirm.
  - 💞 **Heart-to-Heart** — Open-ended prompts meant for meaningful conversation together.
  - ✨ **Sweet Dare** — Playful romantic challenges to complete as a pair.
  - 🔒 **Secret Match** — Pass-and-play privacy screens where one partner locks in a secret choice and the other tries to guess it.
- **Six Curated Categories**: *Memories*, *Love Language*, *Fun & Silly*, *Deep Talk*, *Spicy-but-Classy*, and *Future Dreams*.
- **Custom Quiz Studio**: Create and save custom questions, multiple-choice Secret Match cards, and dares locally in your browser (`localStorage`), playable alongside the built-in deck or as a custom-only game.
- **Personalized Setup & HUD**: Choose from 8 custom SVG love avatars, customize player names (even mid-game), select 5, 8, 10, or 12 rounds, and track turns on a live color-coded scoreboard.
- **Immersive Audio & Visuals**: Synthesized Web Audio API chimes and celebration sounds (with mute toggle), ambient floating particles, fireworks, and an animated Compatibility Ring finale.

---

## 🎮 How to Play

1. Open the live app at **[https://with-the-missus.ai.studio](https://with-the-missus.ai.studio)**.
2. Choose avatars and enter names for **Player 1** and **Player 2**.
3. Pick the number of rounds (`5`, `8`, `10`, or `12`) and filter your favorite **Card Categories** (or add your own cards in **Customize Quiz**).
4. Take turns selecting a masked card from the board, completing the prompt or Secret Match challenge, and collecting hearts until the final Compatibility Scoreboard.

---

## 🛠️ Local Development

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)

### Setup & Commands

```bash
# Install dependencies
npm install

# Start the development server (http://localhost:3000)
npm run dev

# Type-check the project
npm run lint

# Build for production
npm run build
```

---

## 📁 Project Structure

```text
├── index.html                        # Full game UI, styling, bilingual deck (288 prompts), & game engine
├── metadata.json                     # App metadata
├── package.json                      # Dependencies and scripts
├── vite.config.ts                    # Vite configuration
└── src/
    ├── App.tsx                       # React entry component
    ├── main.tsx                      # App bootstrap
    └── assets/
        └── images/                   # 3D icon and README banner artwork
```

---

<div align="center">
  <p>Play anytime at <a href="https://with-the-missus.ai.studio">https://with-the-missus.ai.studio</a></p>
</div>
