# How to submit Task 2

Submit **one link**: the same public repository as Task 1.

The reviewer will look for:

1. **The app and its tests** on main: `src/`, `test/` (30 tests), `package.json` and **package-lock.json**.
2. **`.github/workflows/ci.yml`** that installs with `npm ci`, lints, tests with coverage, caches npm's downloads and
   shows the coverage table on the summary page.
3. **Visible runs in the Actions tab**: at least one failing run and one passing run, both linked in your record.
4. **A required check**: the ruleset on main requires "Lint and test", with screenshots of a blocked pull request.
5. **README**: a "Continuous integration" section with the badge, the evidence links and the numbers
   (`templates/ci-write-up.md`).
6. **Your record**: `docs/ci-record.xlsx`, filled in, saying Ready: Yes.

Before you submit, run `node tools/check-workflow.mjs` in your repository: no FAIL lines. Do not delete failed runs:
they are evidence.
