# Archive

Apps parked here are kept intact but not loaded by the shell. Nothing in this
folder is imported, fetched, or shipped to the browser.

## Scripture (archived 2026-08-31)

The full app plus its generated data, moved here unchanged:

- `apps/scripture/` — `index.js` + `bible.js` + `scripture.css`
- `assets/data/kjv/` — 66 books of KJV text (~4 MB)
- `assets/data/commentary/` — patristic commentary, one file per chapter (~100 MB)

The folder layout mirrors the repo root on purpose: `bible.js` resolves its
data with a relative `../../assets/data` path, so the pieces still line up
with each other in here.

Saved verses and notes (`sc_` localStorage keys) are untouched in the
browser — they just aren't shown, and drop out of Settings backups until the
app is restored.

### To restore

1. Move `archive/apps/scripture` back to `apps/scripture`.
2. Move `archive/assets/data` back to `assets/data`.
3. In `assets/js/shell.js`: re-add
   `import scripture from '../../apps/scripture/index.js';` and put
   `scripture` back in the `APPS` array.
4. Restore the Scripture entries in the root `README.md` and `manifest.json`
   description if you care to.

## Edrin's Saturday workout (archived 2026-10-18, restored 2026-11-28)

The Upper · Calisthenics day was cut from `EDRIN` in `apps/workout/data.js`
on 2026-10-18 and kept in `apps/workout/saturday.js`. It is back in the
program as of 2026-11-28, as Saturday's Calisthenics day at index 4, with
lateral raises added. `saturday.js` stays here only as the copy that was
archived.

Saturday sessions from 2026-08-18 to 2026-10-18 stay out of the week counts,
because the day's `since` is 2026-11-28 (see `dayOn()` in `data.js`). Their
per-exercise numbers are filed by exercise name, so the exercise lab still
has them.
