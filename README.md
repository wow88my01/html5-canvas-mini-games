# HTML5 Canvas Mini-Games (TUAH88)

Open-source notes, prototypes, and performance benchmarks for browser-based HTML5, JavaScript, and arcade-style mini-games targeting Malaysia. Content is published incrementally **3 times per week** (Monday, Wednesday, and Friday, UTC+8).

## Repository Scope
- Core game loop, input buffering, and lightweight collision helpers (`src/`).
- Frame-time pacing, DPR scaling, and mobile touch-latency notes (`docs/`).
- Reproducible release milestones (`v0.x`) and change summaries (`CHANGELOG.md`).

## Planned Directory Layout
- `src/loop-notes.js` — RequestAnimationFrame timing and fixed-timestep reference snippets.
- `docs/mobile-benchmarks.md` — Viewport, audio unlock, and frame-pacing observations.
- `samples/` — Minimal standalone canvas fixtures with no external secrets.
- `CHANGELOG.md` — Weekly update log.

## Weekly Update Cadence
| Day | Focus Area | Primary Output |
| :--- | :--- | :--- |
| Monday | Mechanics & Input | Canvas/JS prototype snippets |
| Wednesday | Performance & UX | Frame-time & touch notes |
| Friday | Packaging & Docs | `CHANGELOG.md` & issue triage |

## References & External Links
- MDN Canvas API guide: `https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API`

## Contribution & Safety Policy
- Use synthetic or public test assets only; never commit API keys, tokens, or session data.
- Report reproduction steps and browser quirks via **Issues**.

## License
Released under an open-source license (see `LICENSE` once added).
