# Example write-up: Bus Pass Checker (Python)

> **Example only.** The CI section of a different project, in a different language, to show the level expected. The
> workflow is in `examples/python-ci.yml`. Write your own; do not copy these sentences.

![CI](https://github.com/OWNER/bus-pass-checker/actions/workflows/ci.yml/badge.svg)

Every push to main and every pull request runs `.github/workflows/ci.yml`: Python 3.13 with pip's downloads cached,
`ruff check .` as the linter, and `pytest` with coverage, failing below 80% of lines. The check **Lint and test** is
required by the ruleset on main.

## Evidence

| What | Link |
|---|---|
| Failing run: `test_expired_pass` failed because the checker treated the expiry day as already expired | run 4 |
| Passing run after the fix (`<` changed to `<=`, and a test for the last valid day added) | run 5 |
| Pull request blocked by the required check | pull request #6 |
| Cache restored (`Cache restored from key: setup-python-Linux-...-pip-...`) | run 8 |

## Numbers

| Measure | Value |
|---|---|
| Install step before caching | 21 s |
| Install step with the cache restored | 9 s (about 57% less) |
| Line coverage | 91% |
| Branch coverage | 84% |

## What I learned

The failing run caught a real off-by-one error that my manual testing missed, because I never tried a pass on its
last day. The cache saves about 12 seconds a run here, more than I expected, because pandas is a large download.
Coverage was 91%, but the uncovered lines were all in the error handling for a missing CSV file, which is exactly
what fails in real use, so I added two tests for it before raising the minimum. Next I would run the tests on Python
3.12 as well with a matrix, because the college server still runs 3.12.
