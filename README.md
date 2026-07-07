<div align="center">

# 🪐 Orbit & Optics

### An interactive 3D solar system storefront — where every planet is a telescope you can buy.

[![Made with Three.js](https://img.shields.io/badge/Three.js-r128-black?logo=three.js&logoColor=white)](https://threejs.org/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)
[![Status](https://img.shields.io/badge/status-active-brightgreen)](#)

**[Live Demo](#) · [Report Bug](#) · [Request Feature](#)**

</div>

---

## ✨ Overview

Astronomy shops sell telescopes through boring grids of product photos.
**Orbit & Optics** turns the catalog into a galaxy.

Six telescopes orbit a sun. Drag to look around. Click a planet, and the camera flies in to reveal the product — specs, price, add-to-cart. No page reloads. No static thumbnails. Just orbits, light, and glass.

Built with plain **HTML, CSS, and JavaScript** — no framework, no build step, no bundler. One file, open it, it runs.

---

## 🎬 Preview

> Add a screen recording or GIF here once deployed. Recommended: 6–10 seconds showing drag → click → zoom → cart.

```
[ screenshot / demo.gif ]
```

---

## 🚀 Features

| Feature | Description |
|---|---|
| 🌌 **Explorable galaxy** | Sun-centered scene with six orbiting planets, each rendered with a procedurally generated texture — zero external image assets |
| 🖱️ **Custom camera rig** | Hand-written drag-to-orbit and scroll-to-zoom controls (no third-party OrbitControls dependency) |
| 🔭 **Click-to-product** | Click any planet — camera flies to it, orbit motion pauses, and a glass detail panel slides in with specs and price |
| 🛒 **Working cart** | Add, increment, decrement, remove, live total, demo checkout flow |
| 🧭 **Guided tour mode** | One click auto-narrates through every planet with captions, then returns you to free orbit |
| 🔊 **Ambient sound** | A synthesized space drone generated live via the Web Audio API — no audio file to load |
| ♿ **Accessible by default** | Keyboard escape to close panels, visible focus states, and full `prefers-reduced-motion` support |
| 📱 **Responsive** | Panels and HUD adapt down to mobile widths |

---

## 🛠️ Tech Stack

- **Three.js** (r128) — scene, camera, lighting, procedural planet textures
- **Vanilla JavaScript** — camera tweening, raycasting, cart state, tour logic
- **CSS3** — glassmorphism UI, custom properties, responsive layout
- **Web Audio API** — synthesized ambient drone (oscillators + LFO filter sweep)
- **Google Fonts** — Fraunces (display), Inter (UI), IBM Plex Mono (data/specs)

No npm. No build tools. No backend. One `.html` file.

---

## 📦 Getting Started

### Run it locally

```bash
# Clone the repo
git clone https://github.com/your-username/orbit-and-optics.git
cd orbit-and-optics

# Just open it — no install, no server required
open orbit-optics.html      # macOS
start orbit-optics.html     # Windows
```

That's it. No `npm install`, no dev server, no config.

### Deploy it

Since it's a single static file, it runs anywhere:

- **GitHub Pages** — push and enable Pages on the repo
- **Netlify / Vercel** — drag-and-drop the file
- **Any static host** — it's just HTML

---

## 🧠 How It Works

```
User drags/scrolls
        ↓
Custom spherical camera control (theta/phi/radius)
        ↓
Click detected → Raycaster hits planet mesh
        ↓
Orbit motion pauses → Camera tweens to planet (eased)
        ↓
Product panel slides in (specs pulled from PLANETS[] data)
        ↓
Add to Cart → Map<id, qty> updates → Cart drawer re-renders
```

Every planet is driven by a single source of truth — a `PLANETS` array holding name, price, specs, orbit radius/speed, color, and tour caption. Add a new planet by adding one object to that array; no other code changes needed.

---

## 📁 Project Structure

```
orbit-and-optics/
└── orbit-optics.html   # Everything: markup, styles, and logic in one file
```

Kept intentionally single-file for zero-friction sharing and deployment. See [Roadmap](#-roadmap) if you want it split into modules.

---

## 🗺️ Roadmap

- [ ] Separate routes for Galaxy / Product / Cart (`/`, `/product/:id`, `/cart`) with browser back/forward support
- [ ] Real product images / textures instead of procedural ones
- [ ] Persistent cart (backend or localStorage-backed)
- [ ] Real checkout integration (Stripe)
- [ ] More planets / filtering by aperture, price, mount type

Contributions welcome — see below.

---

## 🤝 Contributing

1. Fork the repo
2. Create your branch (`git checkout -b feature/new-planet`)
3. Commit your changes (`git commit -m "Add new planet: Zenith 250"`)
4. Push and open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<div align="center">

Built by **[Your Name]** — part of the **Vixora Technologies** portfolio.

*Craftsmanship over output.*

</div>
