# Continuous integration in plain words

**Continuous integration (CI)** means: every time someone pushes or opens a pull request, a fresh computer gets the code,
installs it exactly, and runs the same checks. If anything fails, the pull request shows a red cross, and once the check
is *required* it cannot be merged. Nobody has to remember to run the tests, and "it works on my computer" stops being an
argument.

## The words

| Word | What it means here |
|---|---|
| Workflow | A YAML file in `.github/workflows/`. Ours is `ci.yml`. |
| Event (trigger) | What starts the workflow: a push to main, or any pull request. |
| Job | A list of steps that run on one machine. Ours has one job, named "Lint and test". |
| Runner | The machine. `ubuntu-latest` is a fresh virtual machine for each run, thrown away afterwards. |
| Step | One command (`run:`) or one ready-made action (`uses:`). |
| Action | A packaged step, such as `actions/checkout@v7`. `@v7` means "the latest version 7". |
| Status check | The tick or cross a job leaves on a commit and on its pull request. |
| Artifact | A file a run keeps for download afterwards, such as the coverage file. |
| Cache | Files saved by one run and restored by the next, to save time. |

## The starter ci.yml, line by line

| Line | What it does |
|---|---|
| `name: CI` | The name in the Actions tab. |
| `on: push: branches: [main]` | Runs after every merge, so main itself is always checked. |
| `pull_request:` | Runs on every pull request, from any branch. This is what makes a required check possible. |
| `permissions: contents: read` | The run's automatic token may only read the repository. A test job needs nothing more, so a bad dependency could not push code or change settings. |
| `name: Lint and test` | The job's name, which is also the name of the status check you will make required. |
| `runs-on: ubuntu-latest` | A fresh Linux machine for each run. |
| `timeout-minutes: 10` | A stuck test is stopped after 10 minutes. Without it GitHub waits up to 6 hours. |
| `uses: actions/checkout@v7` | Downloads the commit being checked. |
| `uses: actions/setup-node@v7` with `node-version: 26` | Installs Node.js 26, the current long-term support version. |
| `run: npm ci` | Installs exactly what `package-lock.json` lists, and fails if it disagrees with `package.json`. |
| `run: npm run lint` | ESLint reads every .js and .mjs file (`guides/eslint.md`). |
| `run: npm test` | Node's built-in test runner runs every file in `test/`. |

## Why these choices

- **`npm ci`, not `npm install`.** `npm install` may pick newer versions than you tested with and rewrite the lock file;
  `npm ci` installs the exact same versions every time, or stops.
- **Actions pinned to a major version** (`@v7`) and only from authors you trust (here: GitHub itself). Never `@main`,
  which can change under you. For actions from unknown authors, read the code and pin a full commit ID.
- **Read-only permissions and a time limit**: two lines that cost nothing and remove two whole kinds of accident.
- **One job is enough here.** Bigger projects run lint and tests as parallel jobs, or test on several Node.js versions
  with a `matrix`; both are good extensions once everything else is done.

## What it costs

For public repositories, GitHub's standard runners are free. One run of this workflow takes about a minute.
`node tools/check-workflow.mjs` (run it in your repository) reads the workflow and lists what Task 2 still needs.
