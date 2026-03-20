# WebGL Cannon Physics Simulator

[![WebGL2](https://img.shields.io/badge/WebGL-2.0-990000?logo=webgl)](https://www.khronos.org/webgl/)
[![Three.js](https://img.shields.io/badge/Three.js-r127-000000?logo=three.js)](https://threejs.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

A real-time 3D cannon battle simulation built with **WebGL2**, **Three.js**, and custom physics. Features dual-cannon setup with scene graph architecture, elastic collision resolution, and procedural geometry generation.

---

## Overview

This project implements an interactive cannon simulation engine that demonstrates:

- **Scene graph hierarchy** for hierarchical transformations (cannon base → body → projectiles)
- **Rigid-body physics** with gravity integration and velocity-based collision detection
- **Elastic collision response** for symmetrical ball-to-ball interactions
- **Procedural 3D geometry** (lathed cones, meshes) without external model loaders

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **WebGL2** | Low-level GPU rendering context |
| **Three.js** | Scene management, cameras, materials, geometries |
| **OrbitControls** | Interactive camera navigation |
| **dat.GUI** | Runtime parameter tuning (angles, velocity, firing) |
| **Stats.js** | FPS / performance monitoring |

---

## Key Features

- **Dual symmetrical cannons** with independent horizontal/vertical angle control
- **Real-time physics** — gravity, velocity integration, elastic collisions
- **Camera modes** — Perspective and Orthographic projections
- **Textured materials** — grass ground, metal cannon with roughness mapping
- **Object pooling** for cannonballs (recycled on ground impact)
- **Responsive viewport** — canvas resizes with container

---

## Quick Start

### Option 1: Local HTTP Server (Recommended)

```bash
# Using npx (no install)
npx serve . -p 3000

# Or with npm scripts
npm start
```

Then open `http://localhost:3000` in a modern browser.

### Option 2: Direct File (Limited)

Open `index.html` via `file://` — some features may be restricted due to CORS. A local server is preferred.

---

## Project Structure

```
.
├── index.html          # Entry point, canvas, texture placeholders
├── main.js             # Scene setup, physics loop, cannon logic, UI
├── lib/
│   ├── three.js        # Three.js core
│   ├── OrbitControls.js
│   ├── stats.js
│   ├── dat.gui.js
│   └── dat.gui.css
├── package.json
└── README.md
```

---

## Results / Evaluation

- **Rendering**: 60 FPS target on typical hardware with fog, directional/ambient lighting
- **Physics**: Stable integration with adjustable time step; collisions handled per-frame
- **UX**: dat.GUI controls for horizontal/vertical angles (−90° to 90°), firing speed, and per-cannon fire

---

## License

MIT
