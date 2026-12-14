# Add the app and the workflow

You add Canteen Queue (the app) and its CI workflow to your Task 1 repository on one branch, watch the first run fail,
then make it pass. Allow about an hour.

## 1. Run the app on your computer

1. Install **Node.js 26** (long-term support) from nodejs.org; 22 and 24 work too. Check with `node --version`.
2. In your repository: `git switch main`, `git pull`, then `git switch -c ci/add-app-and-workflow`.
3. Copy **everything inside** the pack's `repo-files/` folder into your repository's top folder. This adds `src/`,
   `test/`, `tools/`, `eslint.config.js`, `package.json` and `.github/workflows/ci.yml`; the app's page replaces
   `public/index.html`, and a fuller `.gitignore` replaces yours. Keep your README, CONTRIBUTING.md, CHANGELOG.md and
   `config/queue.json`.
   Names that start with a dot (`.github`, `.gitignore`) are hidden on macOS: press Cmd+Shift+. in Finder to see them.
4. `npm install`: downloads ESLint into `node_modules/` (git ignores it) and writes **package-lock.json**. Commit the
   lock file: CI's `npm ci` refuses to run without it.
5. `npm run lint`: no output means no problems.
6. `npm test`: 30 tests run, **18 pass and 12 fail**. The failures are TODO 1 and TODO 2 in `src/queue.mjs`. Leave them
   for now: they are your first failing run.
7. `npm start` and open http://127.0.0.1:8080. The board appears, but **Take a token** fails until TODO 1 is written.
   Stop the app with Ctrl+C.

The app reads its settings from environment variables (PORT, STAFF_KEY, AVG_SERVICE_SECONDS and a few more, listed in
`src/config.mjs`), not from `config/queue.json`. That file can stay as part of Task 1's history; Tasks 3 and 4 show why
settings from the environment matter.

## 2. The first run: red, on purpose

```
git add .
git commit -m "Add the queue app, its tests and a CI workflow"
git push -u origin ci/add-app-and-workflow
```

Open a pull request. A yellow dot appears beside the commit, and about a minute later a red cross: **Lint and test**
failed. Open the **Actions** tab, then the run, the job, and the **Test** step: each failing test is listed with what it
expected and what it got. Take a screenshot and put the run's link in the **Runs** sheet of `ci-record.xlsx`.

## 3. Make it green

Write TODO 1 (`formatToken`) and TODO 2 (`estimateWait`); the rules and examples are in the comments above each. Run
`npm test` until all 30 pass, and `npm run lint`. Commit with a clear message and push to the same branch: the pull
request runs again and shows a green tick. That is your passing run; record it too.

Now the app works end to end. In a terminal, start it with a practice staff key (any 12 characters or more):

- macOS or Linux: `STAFF_KEY=practice-key-123 npm start`
- Windows PowerShell: `$env:STAFF_KEY = "practice-key-123"; npm start`

Take two tokens in two browser tabs, then open **Counter staff**, type the key and call the next token.

## 4. Merge, then the rest of Task 2

Ask for a review and merge with **Create a merge commit**. From now on every pull request runs CI. Next:
`guides/required-checks.md` (make the check required), then `guides/caching.md` and `guides/coverage.md` (step 4 of the
task), each on its own branch and pull request.
