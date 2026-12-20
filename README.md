# The Family South Pole Challenge: Globe vs. Flat Disk

An interactive, single-file **Globe vs. Flat Disk** visual built for a family Christmas debate. It turns the classic "Three Points to the South Pole" geometric proof—and Southern Hemisphere nonstop airline routes—into a living-room-friendly side-by-side comparison designed for phones, tablets, laptops, and TV casting.

## What This Project Is

Instead of abstract spherical trigonometry, the app anchors the geometry to three recognizable Equatorial cities and family travelers:

1. **🧭 3-Cousin Compass Challenge**
   - Places three travelers along the Equator—**Quito, Ecuador** (`0.22°S, 78.51°W`), **Nairobi, Kenya** (`1.29°S, 36.82°E`), and **Singapore** (`1.28°N, 103.85°E`).
   - Everyone locks a magnetic compass to **Due South (180°)** and drives straight from `0°` Equator to `90°S`.
   - **3D Globe:** All three paths converge along meridians until everyone meets at **0 miles apart** at the South Pole.
   - **Flat Disk (Gleason / Azimuthal Equidistant):** Moving due south sends travelers radially outward like bicycle spokes, stretching the triangle to **~20,000 miles apart** on opposite edges of the outer ice ring.
   - Includes a **"Lock Spencer's Guess"** prediction prompt and an **⚙️ Edit Names** modal to swap in anyone in the room on the fly.

2. **✈️ $100 Southern Flight Bet**
   - Compares real nonstop commercial routes at `550 mph` cruise across both maps:
     - **Santiago (`SCL`) → Sydney (`SYD`)** — Qantas QF28 (Boeing 787-9, ~14h 10m)
     - **Sydney (`SYD`) → Johannesburg (`JNB`)** — Qantas QF63 (Airbus A380-800, ~14h 30m)
   - Shows flights landing cleanly on the 3D Globe while running out of fuel halfway across the Flat Disk.

## How to Run It

- **GitHub Pages (recommended for sharing/casting):** Open [https://vondubenshire.github.io/pancake-planet-problem/](https://vondubenshire.github.io/pancake-planet-problem/) in any browser.
- **Locally (offline, zero setup):** Open [`index.html`](index.html) directly in any modern web browser. It is a completely self-contained single HTML/CSS/JavaScript file with no build tools, backend, or external dependencies.

## Design Documentation

All planning, rhetorical framing, UX iterations, and prompt blueprints live in [`docs/`](docs/):

- [`docs/ai-mode-chat-export.md`](docs/ai-mode-chat-export.md) — Verbatim export of the full Google AI Mode conversation where this tool was designed.

## Repository Structure

```text
.
├── index.html                  # Self-contained interactive web app
├── docs/
│   └── ai-mode-chat-export.md  # Full Google AI Mode design conversation
├── README.md
└── .gitignore
```
