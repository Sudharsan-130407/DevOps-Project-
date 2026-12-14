## Continuous integration

<!-- Add this section to your README (replace OWNER and REPO in the badge address). -->

![CI](https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg)

Every push to main and every pull request runs `.github/workflows/ci.yml` on GitHub Actions:

1. Install Node.js 26 and the exact dependencies (`npm ci`, with npm's downloads cached).
2. Lint with ESLint (`npm run lint`).
3. Run the 30 tests with coverage (`npm run coverage`); the run fails below 80% of lines.
4. Show the coverage table on the run's summary page and keep `lcov.info` for 7 days.

The check **Lint and test** is required by the ruleset on main: a pull request cannot merge until it passes.

### Evidence

| What | Link |
|---|---|
| A failing run (and why it failed) | |
| A passing run | |
| A pull request blocked by the required check | |
| The run that restored the cache | |

### Numbers

| Measure | Value |
|---|---|
| Install steps before caching (s) | |
| Install steps with the cache restored (s) | |
| Line coverage | |
| Branch coverage | |

### What I learned

<!-- Three or four sentences: what surprised you, what the cache and coverage numbers mean for this project, and
     what you would add to the pipeline next. -->
