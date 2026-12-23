# SURGE // SKILL ASCENT

<div align="center">

![SURGE Banner](https://img.shields.io/badge/SURGE-SKILL%20ASCENT-00f0ff?style=for-the-badge&logo=target&logoColor=black)
![Architecture](https://img.shields.io/badge/Architecture-100%25%20Serverless%20P2P-34d399?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-facc15?style=for-the-badge)
![Framework](https://img.shields.io/badge/Stack-Vanilla%20JS%20%2F%20Canvas%20API-38bdf8?style=for-the-badge)

**A high-precision, twitch-reaction vertical platformer where players race against lethal rising lava and crushing hazard blocks.**

[Play Live Demo](https://surge.vercel.app) • [Features](#features) • [Deployment](#deployment) • [Architecture](#architecture) • [Controls](#controls)

</div>

---

## ⚡ Overview

**SURGE** is an arcade-style vertical skill climber engineered entirely within a lightweight, zero-dependency HTML5 Canvas framework. Players customize their cybernetic suits and ascend a procedural shaft while evading aggressive, dynamic lava that accelerates if you pull too far ahead.

In multiplayer mode, **SURGE** leverages modern WebRTC DataChannels via PeerJS—delivering an authentic, zero-cost, 24/7 serverless P2P multiplayer experience with no persistent Node.js servers, zero cloud compute bills, and ultra-low latency.

---

## ✨ Features

- **Axis-Separated Solid Collision (AABB):** Robust 4-way solid block physics preventing corner ghosting and phase-through glitches on both X and Y axes.
- **Aggressive Dynamic Lava:** A responsive threat system with dynamic catch-up algorithms that surge upward if speedrunners climb too far ahead.
- **Hazard Blocks & Head-Crush Mechanics:** Falling platforms preview their trajectories via laser warning columns before crashing down as solid platforms. Standing beneath them causes an instant crush death!
- **Among Us-Style Waiting Pod:** A pre-game multiplayer lobby where connected players are locked into drop-pod seats. The host holds mission launch privileges with a synchronized `3..2..1` launch countdown.
- **Serverless 24/7 P2P Multiplayer:** Direct peer-to-peer data transport over WebRTC (PeerJS). Host games and share room codes without spinning up backend VPS or WebSocket infrastructure.
- **In-Game Instant Replay:** In-memory ring buffer recording the final 6 seconds of gameplay data for instantaneous playback and highlight reviews.
- **Procedural Organic Route Generation:** Algorithmic generation balancing rhythmic distance archetypes (High, Long, Standard, Micro, and Dive leaps).
- **Web Audio API Sound Synth:** Native procedural audio synthesizer generating 8-bit sound effects without loading heavy audio assets.
- **Mobile & Touch Optimized:** Responsive touch controllers with pointer-capture and full-viewport responsiveness.

---

## 🕹️ Controls

| Action | Keyboard | Touch / Mobile |
| :--- | :--- | :--- |
| **Move Left** | `A` or `Left Arrow` | Left D-Pad |
| **Move Right** | `D` or `Right Arrow` | Right D-Pad |
| **Jump** | `W`, `Up Arrow`, or `Space` | Jump Button |
| **PVP Punch (Multi)** | `F` or `E` | Punch Button |
| **Watch Replay / Exit** | `Escape` | Replay Button |
| **Restart Game** | `R` (Game Over screen) | Retry Button |

---

## 🏗️ Architecture & Network Topology

```
             ┌──────────────────────────────┐
             │       PeerJS Signaling       │
             │   (Free Session Handshake)   │
             └──────────────┬───────────────┘
                            │
               ┌────────────┴────────────┐
               │                         │
     [Host Browser / Pod]     [Client Browser / Crew]
               ▲                         ▲
               │                         │
               └───────── WebRTC ────────┘
                      (Direct UDP)
```

- **Client Engine:** Pure vanilla ES6+ and HTML5 Canvas API. Single-file bundle architecture.
- **Transport Layer:** WebRTC `RTCDataChannel` utilizing PeerJS for automatic STUN resolution and signaling.
- **Network Overhead:** Delta state sync throttled at ~60Hz per active client, transmitting compressed X/Y kinematics and state flags with near-zero latency.

---

## 🚀 Deployment

Because **SURGE** requires zero backend compute, it can be deployed to any static host for free.

### Deploy to Vercel / Cloudflare Pages / GitHub Pages

1. Clone or download the repository:
   ```bash
   git clone https://github.com/your-username/surge.git
   cd surge
   ```
2. Simply deploy static files:
   - **Vercel:** Drag and drop the folder into the Vercel dashboard or run `vercel .`
   - **GitHub Pages:** Push to your repository and enable Pages under repository settings (`main` branch -> root).

### Local Development

Run with any local static HTTP file server:

```bash
# Using Python 3
python -m http.server 8080

# Or using Node npx
npx serve .
```

Open `http://localhost:8080` in your browser.

---

## 🛠️ Configuration & Difficulties

Gameplay variables can be configured inside the `DIFFICULTIES` object in `index.html`:

```javascript
const DIFFICULTIES = {
	EASY:   { baseLavaSpeed: 0.65, warningDuration: 30, fallSpeed: 6.2, hazardInterval: 42, gracePeriod: 120 },
	NORMAL: { baseLavaSpeed: 0.95, warningDuration: 24, fallSpeed: 7.8, hazardInterval: 32, gracePeriod: 80 },
	HARD:   { baseLavaSpeed: 1.35, warningDuration: 18, fallSpeed: 9.6, hazardInterval: 24, gracePeriod: 45 }
};
```

---

## 📄 License

This project is open-source and released under the [MIT License](LICENSE).

---

<div align="center">
Designed and developed by <b>Soushiyans Mansouri</b>
</div>
