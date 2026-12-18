# Site versions

Every update of `privacy.html` or `support.html` is a new version, named by its date (YYYY-MM-DD); a second version on the same day adds .2, .3 (for example 2026-12-19.2).

- Each page says its version and the DayTale build it describes, and links to `history.html`.
- `versions.json` lists every version, oldest first: date, app build, what changed (zh / en / ja).
- `versions/<date>/` keeps both pages exactly as they were published that day, with a line on top that marks the copy as archived. A copy is written once and never changed.
- Each published version is tagged `site-<date>` in git.

Publishing a version (from the DayTale app repository):

1. `python3 scripts/make-site-privacy.py <date> <build> <this folder>/privacy.html`: the privacy page is made from the app's own policy text, so the two match.
2. Edit `support.html`: its version line and what changed.
3. Add the entry to `versions.json`, then `python3 scripts/site-version.py <this folder>`: archives the new version and rewrites `history.html`.
4. Commit, `git tag site-<date>`, push with tags. Only with the owner's yes.
