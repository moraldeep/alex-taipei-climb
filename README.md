# Taipei 101 × Alex Honnold — Interactive Climb Simulator

A cinematic, single-file interactive web experience that simulates Alex Honnold's historic free-climb of Taipei 101 on January 25, 2026 — 101 floors and 508 m (1,667 ft) of vertical glass and steel.

## Demo

Open `index.html` in any modern browser — no build tools, no dependencies, no server required.

## Features

- **Real-time climb simulation** — Climber figure ascends a stylized SVG Taipei 101 skyline at Alex Honnold's actual pace (0.093 m/s)
- **Timer & telemetry** — Live elapsed time, altitude, floor count, and percentage progress
- **Speed control** — 1×, 10×, 60×, 120×, 360× playback speed with a scrub slider
- **Difficulty modes** — Standard, Speed (1.5×), and Endurance (0.7×) multipliers
- **Simulated biometrics** — Heart rate, O₂ level, and climbing power that change with altitude
- **Achievement system** — Unlock badges at floors 25, 50, 75, and summit with toast notifications
- **Day / Night theme** — Toggle between day and night skylines with animated clouds, twinkling city lights, and a sun/moon orb
- **Dynamic atmosphere** — Scene glow shifts at high altitude; summit triggers celebratory particle effects
- **Keyboard shortcuts** — `Space` play/pause, `R` reset, `N` toggle theme
- **Shareable state** — Copy a URL that encodes speed, elapsed time, and difficulty so others can pick up where you left off
- **Responsive layout** — Two-panel grid collapses to single-column on screens below 1100 px
- **Accessibility** — `aria-live` regions, `prefers-reduced-motion` support, semantic landmarks

## Files

| File | Description |
|---|---|
| `index.html` | Full-featured version with biometrics, achievements, difficulty modes, and climb path tracing |
| `index-improved.html` | Alternate version with enhanced 3D depth, refined card styling, and additional stats (pace, scale) |
| `Testportfolio.html` | Separate portfolio page (Moraldeep Sachdeo) — not part of the climb simulator |

## How It Works

The simulation is entirely client-side. A `requestAnimationFrame` loop advances elapsed time by `dt × speed × difficultyMultiplier`, converts that to meters climbed using Alex's real pace, and maps the result onto the SVG tower geometry. All state (climber position, biometrics, achievements, path trace) derives from a single `alexElapsed` variable.

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Space` | Play / Pause |
| `R` | Reset |
| `N` | Toggle Day / Night |

## Tech Stack

- Vanilla HTML, CSS, JavaScript (zero dependencies)
- SVG for the skyline, tower, climber, and climb path
- CSS custom properties for theming
- `requestAnimationFrame` for smooth animation

## License

This project is for personal/educational use.
