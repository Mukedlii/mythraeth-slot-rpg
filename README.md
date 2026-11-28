# MYTHRAETH — Rise of the Runeborn

A mobile-first dark-fantasy hero-collection RPG prototype, maintained as a separate project from `mythraeth-rpg`.

## Phase 1 — UI foundation

- Dark-fantasy game shell with player avatar, level, VIP status, currencies, settings and rankings shortcut.
- Eight-tab navigation: Home, Arena, Heroes, Dungeon, Quests, Shop, Guild and Rankings.
- Arena lobby with champion panel, league badge, opponent cards and reward previews.
- Heroes armory with hero artwork, HP / PWR / DEF / LCK, four equipment slots, Gear Power, Auto Equip, inventory, Craft and Salvage, rarity legend and item actions.
- Reusable UI primitives: `ItemSlot`, `RarityFrame`, `StarRating`, `CurrencyPill`, `GameButton` and `Panel`.
- Local browser save using `localStorage`.
- Responsive mobile and desktop layouts; no game-engine or real-money gambling functionality is included in this phase.

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Verification

```bash
npm run typecheck
npm run build
```

## Current stack

- Next.js 16 / React 19 / TypeScript
- Tailwind CSS 3 and custom responsive CSS
- Lucide icons

The existing source branch currently uses Next.js 16 and React 19; dependencies were kept unchanged to avoid a risky framework downgrade during the UI port.

## Scope boundary

This repository is separate from the original `mythraeth-rpg` repository. The original repository and its branches are not modified by this project. Slot engine, seeded runs, server validation, cloud saves, monetization and anti-cheat are intentionally deferred to later phases.
