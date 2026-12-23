# AETHERLINE — project guidelines

Single-file arcade game (`index.html`), zero external assets, no build step.
Open the file directly or serve it: `python3 -m http.server`.

## Rules for changes
- Keep everything in `index.html`; do not add external scripts, fonts, or images.
- All visuals are procedural (WebGL shader backdrop, canvas entities, CSS HUD).
- Preserve the 90-second booth loop, `?demo` attract mode, and local top-10 leaderboard.
- Controls must keep working with mouse, touch, and WASD/arrows; Space = dash.
- After editing JS, syntax-check the extracted script with `node --check`.
- Original name/art/sound only; no third-party game assets.
