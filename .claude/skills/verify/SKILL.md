---
name: verify
description: Check a change to the RunBook cricket scorer with its tests, build and a full scored match in a browser. Use after changing code or styles, and before calling work finished.
---

# Verify RunBook

```sh
npm ci
npx vitest run --exclude 'src/test/e2e/**'
npm run build
npx playwright test scoringFlow      # sets up and scores a match
```

`npm test` on its own currently fails, because Vitest also picks up the two Playwright files in `src/test/e2e/`. The `--exclude` above avoids that.

If Playwright cannot find its browser, run `npx playwright install chromium`. In a Claude cloud session use the installed one instead: copy the config to a temporary file that sets `launchOptions.executablePath` to `/opt/pw-browsers/chromium`, pass it with `-c`, and delete it afterwards.

`visualMatch` compares against screenshots taken on macOS, so it cannot pass on Linux. Do not replace those screenshots to make it pass.

There is no type check script and no `tsconfig.json`, so type errors are not caught.

## By change

- Scoring rules: add a case for the exact ball (wide, no-ball, bye, free hit, run out) and check strike, over count and extras.
- Storage: score a few balls, reload, and check the match resumes where it stopped.
- Screens: check at 390 × 844 in light and dark.

## Baseline

On `main`, 24 December 2026: 4 of 4 unit and integration tests, the build and the scoring flow passed.
