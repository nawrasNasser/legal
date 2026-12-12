# Legal Pages — Nauras Nasser

Static GitHub Pages site hosting Impressum (legal notice) and privacy policies for all projects.

## Structure

- `index.html` — Shared publisher Impressum, website privacy policy, and project directory
- `styles.css` — Shared stylesheet
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `<project-slug>/` — One subdirectory per app/project:
  - `mine-sweeper-neon/index.html`
  - `mine-sweeper-neon/privacy.html`
  - `mine-sweeper-neon/impressum.html`
  - `light-the-lane/index.html`
  - `light-the-lane/privacy.html`
  - `light-the-lane/impressum.html`

## GitHub Pages Setup

1. Push the `main` branch to `https://github.com/nawrasNasser/legal`.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.

## Live URLs (after Pages deploys)

- Publisher root: `https://nawrasnasser.github.io/legal/`
- Embercount: Minesweeper — Privacy Policy: `https://nawrasnasser.github.io/legal/mine-sweeper-neon/privacy.html`
- Embercount: Minesweeper — Impressum: `https://nawrasnasser.github.io/legal/mine-sweeper-neon/impressum.html`
- Light the Lane — Privacy Policy: `https://nawrasnasser.github.io/legal/light-the-lane/privacy.html`
- Light the Lane — Impressum: `https://nawrasnasser.github.io/legal/light-the-lane/impressum.html`

## Embercount rebrand

The public game name is Embercount: Minesweeper (formerly Mine Sweeper Neon). Keep the `mine-sweeper-neon/` URL path and `com.nasser.minesweeper.neon` application ID stable so existing store and in-app references remain valid.

## Voltflit

- Overview: https://nawrasnasser.github.io/legal/voltflit/
- Privacy: https://nawrasnasser.github.io/legal/voltflit/privacy.html
- Impressum: https://nawrasnasser.github.io/legal/voltflit/impressum.html
