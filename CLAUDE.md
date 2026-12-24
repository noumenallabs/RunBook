# RunBook

A mobile cricket scorer that works offline. React and Vite, with Tailwind CSS 4.

- `src/engine/`: scoring rules, with no interface code. `src/db/`: IndexedDB storage. `src/hooks/`: connects the two.
- `src/app/components/cricket/`: screens. `src/app/components/ui/`: shared parts from shadcn/ui.
- A match is a list of events. Change the score by adding events, never by editing totals.
- Older files and tests call the app StumpScore.
- Use npm. CI installs from `package-lock.json`.

## Principles and checks

- `docs/PRODUCT.md`, `docs/DESIGN.md` and `docs/SECURITY.md`
- Before calling work finished, use the `verify` skill in `.claude/skills/verify/`.
