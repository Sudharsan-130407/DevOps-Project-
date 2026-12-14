# Make the check required before merging

A red cross is only a warning until the check is **required**. Then GitHub greys out the merge button until the check
passes, for everyone, including you.

## Add it to your ruleset

1. The check must have run at least once in the repository (your first pull request did that). The list in step 4
   offers checks GitHub has seen recently.
2. **Settings > Rules > Rulesets**, open `protect main` (from Task 1).
3. Tick **Require status checks to pass**.
4. Click **Add checks**, type `Lint and test` and choose it (the source is GitHub Actions).
5. Optional: tick **Require branches to be up to date before merging**. The pull request must then contain the newest
   main before it merges, so the check has tested exactly what main will become. It is stricter, and means more
   "Update branch" clicks.
6. **Save changes**. Screenshot the rules.

## Prove it works

1. New branch: `git switch -c test/prove-required-check`.
2. Break something small on purpose: in `src/queue.mjs` change `padStart(3, '0')` to `padStart(2, '0')`.
3. Commit, push and open a pull request. When the run fails, the merge box says **Merging is blocked** and names the
   failing check. Screenshot it.
4. Put the line back, commit and push. The check turns green and the merge button works again. Screenshot that too.
5. This pull request changed nothing in the end: close it without merging and delete the branch. (Merging it is also
   fine; the history then shows the round trip.)

Record both screenshots and the pull request link in the **Required check** sheet.

## Good to know

- The check's **name** matters, not the workflow file name. If you rename the job, update the ruleset.
- A required check that never runs (for example, a workflow that skips pull requests) blocks every merge with
  "Expected: Waiting for status to be reported". Keep `pull_request:` in the triggers.
- Working alone with approvals set to 0, the required check is now the thing that stops a broken change.
