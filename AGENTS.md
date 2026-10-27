# todolist

A habit and task tracker built with Vite, React and Tailwind. Local state, no backend.

## Stack

- Vite + React + TypeScript
- Tailwind CSS
- npm, `package-lock.json` is the only lockfile

## Commands

| what | command |
|---|---|
| install | `bun install --frozen-lockfile` |
| dev | `bun run dev` |
| build | `bun run build` |
| preview | `bun run preview` |
| typecheck | `bun run typecheck` |
| lint | `bun run lint` |
| env check | `bun run env:check` |

## Layout

- `src/App.tsx` — the whole app: list state, add/remove, persistence
- `src/main.tsx`, `src/index.css` — entry and styles
- `public/` — static assets
- `index.html` — Vite entry

## Env

No runtime env is required. `.env.example` exists for parity; `bun run env:check` keeps it honest.

## Design direction

`DESIGN.md` holds the palette with computed ratios and the dial line. Read it before changing colours: several greys in this repo were previously below 4.5:1 on white.

## Guardrails

- Every interactive element has a real behaviour or it is removed.
- No invented content: no fabricated streak counts, productivity statistics or "you vs last week" deltas unless the value comes from real stored state.
- Every list view has three states: loading, empty, error. An empty list is the normal first run and must render a real message, not a blank column.
- Text never goes below 12px, and body text never below 16px.
- Never delete or overwrite without an explicit instruction from Rahman.

## Verify a change

`bun run build && bun run typecheck && bun run env:check`
