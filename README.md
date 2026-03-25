# Soundless Sampler

A playful browser-based "music" maker that builds looping tracks using only text-based patterns (e.g., kick/snare/hat grids) and Web Audio synthesis—no audio files required. Users can create multiple 8–32 step patterns, adjust tempo/swing/volume per track, and save/load their grooves from localStorage with a simple preset system. The UI is split into clear components: transport controls, track list, step sequencer grid, synth/mixer panel, and a preset library modal, all styled with Tailwind and shadcn/ui.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
