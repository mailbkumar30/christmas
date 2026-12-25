# 🎄 Merry Christmas Website

A festive, fully interactive Christmas website with snowfall, Santa on his sleigh, Christmas lights, music, and four holiday sections.

## ✨ Features

| Section | Description |
|---------|-------------|
| 📸 **Memories** | Pre-designed photo gallery of cherished Christmas moments |
| 🎁 **Gift** | Animated gift box — click to unwrap and reveal a hidden message |
| ✨ **Surprise** | Six flip cards, each hiding a fun Christmas secret or fact |
| 💌 **Letter** | Write a Christmas letter to a loved one; save or print it |

### 🎨 Visual Effects
- **Ice / Snowfall** — Canvas-based snowflakes, stars, and ice crystals drifting down
- **Santa on Sleigh** — 🦌🛷🎅 animated across the sky
- **Christmas Lights** — Glowing, flickering coloured bulbs across the top
- **Starfield** — Twinkling stars in the hero background
- **Confetti** — Bursts when you unwrap the gift or send your letter

### 🎵 Music (Web Audio API — no files needed)
- **Jingle Bells**
- **Silent Night**
- **Deck the Halls**

Use the floating player (bottom-right) to play, skip songs, and adjust volume.

## 🚀 Getting Started

No build step or server required — just open `index.html` in any modern browser.

```bash
# Clone and open
git clone https://github.com/YOUR_USERNAME/Christmas.git
cd Christmas
# Open index.html in your browser
```

Or deploy to **GitHub Pages**:

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set Source to `main` branch, root `/`
4. Your site will be live at `https://YOUR_USERNAME.github.io/Christmas/`

## 🛠 Customising

- **Memories cards** — Edit the `.memory-card` blocks in `index.html`
- **Gift message** — Find `#giftMessage` in the HTML and change the text
- **Surprise facts** — Edit the `.s-card-back` blocks
- **Colors** — Adjust the CSS variables at the top of the `<style>` block:
  ```css
  :root {
      --red: #c41e3a;
      --green: #165b33;
      --gold: #ffd700;
  }
  ```

## 🌐 Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Music requires Web Audio API (all modern browsers support it — click Play to start, as browsers require a user gesture).

---

🎅 *Made with love and holiday spirit — Merry Christmas!* ❄️
