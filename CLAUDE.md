# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:3000 (auto-opens browser)
npm run build     # Build for production → ./build directory
```

No test framework is configured — testing is manual via the browser.

## Architecture

Single-page React app (TypeScript + Vite) implementing a 3-box treasure hunt game.

**Entry point:** `src/main.tsx` → `src/App.tsx`

**All game logic lives in `src/App.tsx`:**
- State: `boxes` (array of 3 `{id, isOpen, hasTreasure}`), `score`, `gameEnded`
- `initializeGame()` randomly assigns treasure to one of the 3 boxes
- `openBox(id)` handles click → updates state → triggers audio + animation
- Score: +$100 for treasure, -$50 for skeleton
- Game ends when treasure is found or all boxes are opened

**Audio:** `src/audios/chest_open.mp3` (treasure) and `chest_open_with_evil_laugh.mp3` (skeleton), played via HTML Audio API directly in `App.tsx`.

**Assets:** `src/assets/` contains PNG images for treasure box states (closed, opened, opened_skeleton) and a key icon used for custom cursor on hover.

**UI components:** `src/components/ui/` is a full shadcn/ui library (Radix UI + Tailwind). The game currently only uses `Button`. Add new UI primitives from this directory rather than installing new packages.

**Styling:** Tailwind CSS v4 (pre-compiled in `src/index.css`). Design tokens (colors, spacing) are in `src/styles/globals.css`.

**Animations:** Uses the `motion` library (Framer Motion) for 3D flip effects on box opening.
