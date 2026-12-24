# Design principles

Points marked (assumed) were inferred from the code and need the owner to confirm them.

The full specification is `src/imports/pasted_text/cricket-scorer-design-v2.md`. In short:

- Built for 390 × 844 first, readable in sunlight and usable with one thumb.
- The keypad works the way cricket is scored: runs, delivery type and modifier, not one key per outcome.
- Scoring keys are 60 px. Everything else is at least 44 px.
- Colour never carries meaning alone. Pair it with a letter, shape or icon.
- Use the tokens in `src/styles/theme.css`, which cover light, dark and motion.
- Destructive actions ask first. Scoring a ball never does, because undo covers it. (assumed)
