<a id="top"></a>

<div align="center">

<img src="./assets/readme/banner.svg" alt="Ping Pong Game Banner" width="100%" />

<br/>

<p>
  <a href="https://pingpong-game-gules.vercel.app"><img src="./assets/readme/badges/live.svg" alt="Live Demo" /></a>
  <img src="./assets/readme/badges/game.svg" alt="60 FPS vs AI" />
  <img src="./assets/readme/badges/js.svg" alt="HTML CSS JS" />
</p>

<p>
  <a href="#features"><b>Features</b></a> ·
  <a href="#controls"><b>Controls</b></a> ·
  <a href="#customize"><b>Customize</b></a> ·
  <a href="#quick-start"><b>Play Locally</b></a>
</p>

<img src="./assets/readme/divider.svg" alt="" width="100%" />

</div>

## ✨ Overview

A snappy, responsive **HTML5 Canvas Ping Pong** game running at **60 FPS** on phones, tablets, laptops, and desktops. Control the left paddle with mouse or touch and rally against the right-side computer AI paddle with angle-based rebound physics.

<a id="features"></a>

## 🎮 Features

- **Full-viewport responsive canvas** (auto-resizes on `resize` / `orientationchange`)
- **Smooth AI opponent** tracking ball motion with adjustable difficulty factor
- **Dynamic bounce angles** based on paddle impact point + escalating ball speed
- **Touch-ready mobile play** with disabled accidental scroll/zoom gestures
- **Classic dotted net &amp; live canvas scoreboard**

<a id="controls"></a>

## 🕹️ Controls

- **Desktop:** Move your mouse up/down anywhere over the canvas to steer the left paddle.
- **Mobile / Touch:** Drag your finger vertically anywhere on the screen.

<a id="customize"></a>

## ⚙️ Customize Gameplay (`main.js`)

<details>
<summary><b>Click to view tweakable physics &amp; AI constants</b></summary>
<br/>

```js
const paddleWidth = 18,
      paddleHeight = 120,
      paddleSpeed = 8,
      ballRadius = 12,
      initialBallSpeed = 16,
      maxBallSpeed = 50;

// AI tracking speed inside update() — lower = easier, higher = harder
com.y += (ball.y - (com.y + com.height / 2)) * 0.1;
```

</details>

<a id="quick-start"></a>

## 🚀 Play Locally

```bash
git clone https://github.com/Y1522/Pingpong_Game.git
cd Pingpong_Game

python -m http.server 8080
# Open http://localhost:8080
```

## 📁 Repository Structure

```text
Pingpong_Game/
├── index.html   # Page markup & canvas element
├── style.css    # Fullscreen layout & touch handling
├── main.js      # 60 FPS loop, physics, input & AI paddle
└── README.md
```

<img src="./assets/readme/divider.svg" alt="" width="100%" />

<div align="center">
  <sub>Built by <a href="https://github.com/Y1522">Youssef Sayed (@Y1522)</a> · Live at <a href="https://pingpong-game-gules.vercel.app">pingpong-game-gules.vercel.app</a> · <a href="#top">▲ Top</a></sub>
</div>
