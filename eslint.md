# The linter: ESLint

A linter reads code without running it and points out likely mistakes: a variable that is never used, `==` where `===`
was meant, a name that does not exist. It catches in a second what a reviewer might miss.

## The settings, line by line (eslint.config.js)

| Part | What it does |
|---|---|
| `globalIgnores(['coverage/', 'node_modules/'])` | Never read these folders. |
| `js.configs.recommended` | ESLint's recommended rules: the mistakes that are almost always bugs. |
| `globals: { ...globals.node }` | Tells ESLint about Node's built-in names (`process`, `console`, `URL`), so they do not look undefined. |
| `eqeqeq: ['error', 'always']` | `===` and `!==` only. `'7' == 7` is true; `'7' === 7` is not. |
| `'prefer-const': 'error'` | A variable that never changes must be `const`, so a reader knows it will not. |
| `'no-var': 'error'` | `let` and `const` only. |
| `files: ['public/**/*.js']` with browser globals | The page script runs in the browser, where `document` and `window` exist. |

## Use it

- `npm run lint` checks everything. No output means no problems.
- `npx eslint --fix .` fixes what it safely can (for example `let` that should be `const`). Read the changes before you
  commit them.
- A message reads: file, line:column, the problem, and the rule's name. Look the rule up on eslint.org if it is unclear.

## See it fail in CI (for the Lint sheet)

On a branch, add a slip on purpose, for example in `src/queue.mjs`:

```js
const unused = 42;
```

Push and open a pull request: the **Lint** step fails with `'unused' is assigned a value but never used
(no-unused-vars)`, before the tests even run. Record it in the **Lint** sheet, remove the line, push again, and close or
merge the pull request. Problems you meet for real while writing the TODOs count too.

## Do not "fix" a rule by switching it off

Turning a rule off, or adding `// eslint-disable-next-line` everywhere, makes the red cross go away and the bug stay.
If a rule is truly wrong for one line, disable it for that one line with a comment explaining why, and expect a reviewer
to ask about it.
