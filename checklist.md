# Task 2 checklist: continuous integration

## The app

- [ ] npm test passes all 30 tests on my computer, with TODO 1 and 2 written by me
- [ ] package-lock.json is committed
- [ ] npm run lint shows no problems

## The workflow

- [ ] Runs on pushes to main and on every pull request
- [ ] npm ci, then lint, then tests
- [ ] permissions: contents: read, and timeout-minutes set
- [ ] cache: npm on setup-node
- [ ] npm run coverage, the coverage table on the summary page, lcov.info kept as an artifact

## Evidence

- [ ] A failing run and a passing run, both linked in the record
- [ ] "Lint and test" required by the ruleset, and a screenshot of a blocked pull request
- [ ] The Cache sheet filled in from three runs, with an honest comment on the result
- [ ] Coverage totals copied from the summary page

## Before you submit

- [ ] tools/check-workflow.mjs shows no FAIL line
- [ ] README has the CI section with the badge
- [ ] ci-record.xlsx says Ready: Yes and is in docs/
- [ ] No token or secret in any file or log
