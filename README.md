# Puzzle Pig Demo

Public demo of Puzzle Pig, showing a kid's phone and a parent's phone side by side. Data resets on refresh.

- **Live demo:** https://cleartrackapps.com/puzzle-pig-demo/
- **Full app repo:** https://github.com/rapunzlnflt-afk/puzzle-pig (changes there do not sync here)

| File | Purpose |
|------|---------|
| `index.html` | Instructions and launch page |
| `demo.html` | The two phones side by side |
| `app.html` | The demo app, opened once per role |

## Rules to keep

- Every storage key uses the `ppDemo:` prefix, and the reset removes only those keys. All CleartrackApps apps and demos share the cleartrackapps.com origin, so they share one browser storage area. Never read or clear unprefixed keys.
- The sample family is fictional.

## Release

Push to `master`. GitHub Pages deploys it.
