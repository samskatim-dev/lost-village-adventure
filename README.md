# THE LOST VILLAGE ADVENTURE

Single-page player for the 50 s 3D animated short (9:16, 1080x1920).

- `page.gz.b64` — gzipped single-file HTML page (video player, timeline, 8 scene buttons, 5 s test button). Decoded by `.github/workflows/pages.yml` to `dist/index.html`.
- The workflow (workflow_dispatch, input `film_url`) downloads the film into `dist/film.mp4` and deploys `dist/` to GitHub Pages.

Page: https://samskatim-dev.github.io/lost-village-adventure/
