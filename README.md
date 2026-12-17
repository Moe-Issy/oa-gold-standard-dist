# Gold Standard — distribution

Build output for the **Gold Standard** WordPress theme, used by OA Enterprise.

This repository exists so that sites running the theme can check for updates.
WordPress fetches `update.json` as an anonymous visitor, which is why this half
is public; the theme's source and history live in a private repository.

- `update.json` — the current release: version and download URL
- `releases/` — the built zips

Nothing here is edited by hand. Both files are written by the release workflow
in the source repository when a version tag is pushed.
