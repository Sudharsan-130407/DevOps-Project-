# Read a failed run, and fix the usual set-up errors

## Read a failed run

1. On the pull request, click **Details** beside the red cross, or open the **Actions** tab and the run.
2. The job page lists the steps; the failed one has a red cross and is already open. Read from the **first** error
   down: later errors are often caused by the first.
3. In the **Test** step, Node's test runner prints each failing test with `expected` and `actual`, then a summary:
   `# tests 30`, `# pass 18`, `# fail 12`.
4. Fix it on your computer, run the same command there (`npm test`, `npm run lint`), then push. The pull request runs
   again by itself.

**Re-run jobs** (top right) runs the same commit again. Use it only when the failure had nothing to do with your code,
such as a download that timed out. Re-running a real failure only gives the same red cross.

## A failure that is not a test

| What the log says | What it means | Fix |
|---|---|---|
| `npm ci can only install packages when your package.json and package-lock.json ... are in sync` | You changed package.json but not the lock file | Run `npm install` on your computer and commit package-lock.json |
| `The npm ci command can only install with an existing package-lock.json` | The lock file was never committed | Commit package-lock.json (check .gitignore does not list it) |
| `Dependencies lock file is not found` | `cache: npm` needs package-lock.json | Same: commit the lock file |
| `Invalid workflow file` with a line number | A YAML mistake: usually indentation or a tab | Indent with spaces, two per level; `node tools/check-workflow.mjs` finds tabs |
| The workflow never starts | The file is not in `.github/workflows/`, or does not end in .yml | Move or rename it |
| ESLint says it couldn't find an eslint.config file | The ESLint settings file was not copied | Copy `eslint.config.js` from repo-files/ |
| `Error: Cannot find package '@eslint/js'` | The dev dependencies were not installed | Check package.json has them, run `npm install`, commit the lock file |
| `The job running on runner ... has exceeded the maximum execution time of 10 minutes` | A test or the app hung | Run `npm test` on your computer and find the test that never ends |

## Keep the evidence

For the task you need **one failing run and one passing run**, each with its link. The first run of the starter is the
natural failing run. If your first run was green (you wrote the TODOs first), make a failing run on purpose on a new
branch: change `padStart(3, '0')` to `padStart(2, '0')` in `src/queue.mjs`, push, open a pull request, record the red
run, then close the pull request without merging and delete the branch.
