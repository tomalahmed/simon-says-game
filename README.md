# Simon Says

A neon-inspired take on the classic Simon Says memory game, built with vanilla JavaScript and Vite.

Watch the color sequence, repeat it, and see how many rounds you can remember as the game speeds up.

## Play Online

[Play Simon Says](https://simonsays-braingame.netlify.app/)

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/502a3a04-1908-415c-bba2-e6a8fd81cbc0" />  <img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/1ec21817-ada2-4919-a2ce-f81a76727e8f" />



## Features

- Classic Simon Says gameplay with four colored pads
- Synthesized tones for each pad and a game-over sound
- Increasing pace as the sequence grows
- Current score and best score tracking
- Best score saved locally in your browser
- Responsive layout for desktop and mobile

## Getting Started

### Requirements

- [Node.js](https://nodejs.org/) 20.19+ or 22.12+
- npm

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

Open the local URL printed in your terminal.

### Build and preview

```bash
npm run build
npm run preview
```

The production build is generated in `dist/`.

## How to Play

1. Select **Start**.
2. Watch and listen to the sequence.
3. Repeat it by selecting the colored pads in the same order.
4. Each completed sequence adds another color and increases the pace.
5. If you make a mistake, select **Try Again** to start a new game.

## Tech Stack

- JavaScript (ES modules)
- HTML and CSS
- [Vite](https://vite.dev/)
- Web Audio API and HTML audio

## Project Structure

```text
.
├── index.html
├── public/
│   ├── favicon.svg
│   └── icons.svg
└── src/
    ├── assets/
    │   └── faaah.mp3
    ├── audio.js
    ├── game.js
    ├── main.js
    └── style.css
```

## Notes

- Audio playback starts after your first interaction, as required by browser autoplay policies.
- Your best score is stored in browser `localStorage`; clearing site data resets it.

---

Made by [natomal.me](https://natomal.me)
