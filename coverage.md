# Test coverage: what it measures and what it does not

Coverage counts which lines, branches (each side of an `if`) and functions ran while the tests ran. It finds code that
**no test touches**. It does not prove the tests check the right things.

## Run it on your computer

`npm run coverage` runs the tests with Node's built-in coverage, prints a table, and writes `lcov.info` (a standard
coverage file that many tools read; `.gitignore` keeps it out of git). Then:

```
node tools/coverage-summary.mjs lcov.info --min 80
```

prints one row per file, and exits with an error if less than 80% of the lines ran. With the reference answers for the
TODOs, the app is at about 98% of lines.

## Add it to the workflow

On a new branch (`ci/coverage-report`), in `.github/workflows/ci.yml`, replace the Test step with these three:

```yaml
      - name: Test, with coverage
        run: npm run coverage

      - name: Coverage table (also on the summary page)
        if: ${{ !cancelled() }}
        run: node tools/coverage-summary.mjs lcov.info --min 80

      - name: Keep the coverage file for 7 days
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v7
        with:
          name: coverage-lcov
          path: lcov.info
          retention-days: 7
```

- `if: ${{ !cancelled() }}` runs the step even when the tests failed, so a red run still shows its coverage.
- The tool writes the table to the run's **summary page** (it appends to the file GitHub names in
  `GITHUB_STEP_SUMMARY`). Open the run and scroll down: the table is there, no log reading needed.
- The artifact appears at the bottom of the summary page as `coverage-lcov`, for 7 days.

`node tools/check-workflow.mjs` should now show PASS for Dependency cache, Coverage and Coverage table.

## Read the numbers honestly

- **Only files the tests load are counted.** `src/server.mjs` starts the real server, which no test does, so it is not
  in the table at all. "98%" means 98% of the loaded lines, not of the project.
- **Lines are the easy number.** Branches show whether both sides of each `if` ran; they are usually lower.
- **100% is not the goal.** A test that runs a line without checking its result adds coverage and proves nothing.
  Aim for the risky parts: the rules in `src/queue.mjs`, the error answers in `src/app.mjs`.
- **The minimum protects the future.** 80% stops someone adding a large untested feature without anyone noticing.

In the **Coverage** sheet, copy the totals for lines, functions and branches. In **Questions**, name the least-covered
file and describe one test that would raise it.
