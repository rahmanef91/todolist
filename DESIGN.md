# TugasKu, design direction

## What this is

A single-screen to-do list for one person on their own browser. No accounts, no sync, no second view. The whole job is: read the list, tick a box, add a line, delete a line.

## Direction

Working notes on a pad, not a dashboard. The page is one white card on a pale ground, with the list as the only thing that grows. It should look like something you leave open in a pinned tab: quiet ground, one saturated control, nothing asking for attention that is not the next task. The reference is a paper checklist on a desk, not a SaaS console.

## Palette

Tailwind slate/indigo defaults, used as-is; no custom tokens exist in `src/index.css`.

| token | value | use |
|---|---|---|
| ground | `slate-50` `#f8fafc` | page background |
| surface | `white` `#ffffff` | the list card |
| `fg` | `slate-900` `#0f172a` | headings, body, 17.85:1 on white |
| `muted` | `slate-600` `#475569` | subheading, counts, empty state, 7.58:1 on white |
| `accent` | `indigo-600` `#4f46e5` | the add button and focus rings only, 6.29:1 on white |
| `done` | `emerald-600` `#059669` | the ticked-circles only, 3.77:1 on white (icon, needs 3:1) |

Text never drops below `slate-600`. `slate-400` (`#94a3b8`, 2.56:1) is not used for text anywhere in this repo.

## Type

- Display and body: the Tailwind `font-sans` stack. This is a utility app with no typographic argument to make; a webfont would cost a network round trip for a screen nobody reads for pleasure.
- Scale: `text-3xl` (30px) for the app name, `text-xs` (12px) uppercase for the list header, `text-base` (16px) for tasks and body. Nothing below 12px.

## Dial

```
ENERGY  1   /* one card, one accent, no decoration */
RHYTHM  1   /* a list is uniform by nature; rows must not vary to look designed */
MOTION  1   /* hover and focus only, plus the row enter/exit that confirms add and delete */
```

## Motion

`framer-motion` animates a row in on add (fade plus 10px rise) and out on delete (fade plus sideways exit). Those two carry information: a new task arrived, a deleted task left. Nothing else moves. `useReducedMotion()` turns both off when the OS asks for reduced motion; hover and focus transitions stay.

## Allowed

- A single `rounded-2xl` card with one soft shadow, because it is the only surface and the shadow is what separates it from the ground.
- Uppercase 12px labels with wide tracking for the list header, as a ledger-style divider rather than a heading.
- Lucide icons for the three verbs (add, toggle, delete) because they are the verbs; each carries an `aria-label`.

## Forbidden

- Fabricated content of any kind: no sample tasks prefilled, no "12 tasks done today" counters beyond the real completed/total, no testimonials, no stats.
- Decorative gradient, orb, grid, or glow behind the card.
- Any text colour lighter than `slate-600`.
- Row actions hidden behind hover on a touch viewport (`max-sm:opacity-100` is the floor).
- Em dash in shipped copy.
- A second view, a settings panel, or a theme toggle. This app is one screen.

## Where it lives

There are no design tokens in this repo. Colours come from Tailwind utility classes in `src/App.tsx`; `src/index.css` holds only the three `@tailwind` directives.
