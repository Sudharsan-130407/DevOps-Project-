# Cache the dependencies, and measure it honestly

Every run starts on a fresh machine, so `npm ci` downloads every package again. `actions/setup-node` can keep npm's
download folder between runs: one line, `cache: npm`.

## Add it

On a new branch (`ci/cache-npm`), in `.github/workflows/ci.yml`, under the setup-node step:

```yaml
      - name: Install Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 26
          cache: npm
```

## How it works

- The cache is npm's own download folder (`~/.npm`), not `node_modules`. `npm ci` always deletes `node_modules` and
  rebuilds it from the lock file, which is what you want in CI.
- The cache's key includes a fingerprint (hash) of `package-lock.json`. Change a dependency and the key changes: the
  next run misses, downloads, and saves a new cache.
- The first run with `cache: npm` has nothing to restore. Its **Post Install Node.js** step saves the cache. The
  run after that restores it.
- In the log, the **Install Node.js** step says `Cache restored from key: node-cache-...` on a hit, or
  `npm cache is not found` on a miss.
- GitHub deletes caches that have not been used for 7 days, and keeps up to 10 GB per repository.

## Measure it

Fill in the **Cache** sheet with three runs:

1. A run **before** you added `cache: npm` (any green run from earlier).
2. The **first** run with `cache: npm` (it saves the cache).
3. The **next** run (push any small change): it restores the cache.

For each, open the job and write the seconds shown beside **Install Node.js** and beside **Install exactly what
package-lock.json lists** (`npm ci`). The sheet adds them up and works out the saving. Restoring the cache takes time
too, which is why both steps count.

**Be honest about the result.** This project has only a handful of packages, so the saving may be a few seconds, or
nothing at all on a fast day. That is a real finding: write it down and explain it. Caching pays off when there are
hundreds of packages to download; it is still worth knowing how to set it up and how to prove it works (the "Cache
restored" line).
