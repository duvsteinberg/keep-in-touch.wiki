Plain HTML, CSS and JavaScript with no dependencies, built by one Node script. The briefing for coding sessions is [CLAUDE.md](https://github.com/duvsteinberg/keep-in-touch/blob/main/CLAUDE.md).

## Layout

| Path | What it is |
|---|---|
| `src/app.html` | The page: screens, styles and app logic |
| `src/engine.js` | The relationship engine: import, day-one guess, picking, learning, stats ([ENGINE.md](https://github.com/duvsteinberg/keep-in-touch/blob/main/ENGINE.md)) |
| `src/vcard.js` | The contacts-file reader (vCard 2.1, 3.0, 4.0) |
| `build.js` | Builds `index.html`, `manifest.webmanifest`, `sw.js` (generated; never edit by hand) |
| `test/test.js` | Engine tests |
| `check/` | The app check on emulated phones, test fixtures, and the personal-data guard |
| `sim/` | The simulation on fake contact books, and its report |

## Build and check

```
node build.js
node --test test/test.js
node check/fixture.js && node check/page-check.js        # emulated Android phone (needs Playwright)
KIT_PHONE=iphone node check/page-check.js                # emulated iPhone (Safari's engine)
node check/no-personal-data.js
node sim/simulate.js                                     # after engine changes; commit sim/SIM-REPORT.md
```

GitHub runs all of these except the simulation on every pull request.

## Rules

1. **Privacy comes from how it's built.** No network requests except the app's own files. `build.js` writes a Content-Security-Policy that allows only the app's own address and its own scripts (by hash). Never loosen it.
2. **The repository is public:** never commit real names, numbers, contact files or backups. Sample contacts are invented (555-01xx numbers). `.gitignore` and `check/no-personal-data.js` block contact exports and backups.
3. **Don't break saved data.** The storage key is `kit.v0.state`; older backups must keep loading (a test covers it).
4. **Generated files** come from `node build.js`. The service worker's cache name changes with every build, which is how installed apps update.
5. **`main` is protected.** Work on a branch, open a pull request, wait for the green check; the maintainer merges. GitHub Pages redeploys in about a minute.
6. **During a tester round the engine is frozen:** bug fixes only, so every tester runs the same engine.

## Releases

Each version from v0.1.4 on is tagged (`v0.1.4`) with notes on the [releases page](https://github.com/duvsteinberg/keep-in-touch/releases) and in [CHANGELOG.md](https://github.com/duvsteinberg/keep-in-touch/blob/main/CHANGELOG.md).
