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

## GitHub Pages Setup

1. Push the `main` branch to `https://github.com/nawrasNasser/legal`.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.

## Live URLs (after Pages deploys)

- Publisher root: `https://nawrasnasser.github.io/legal/`
- Mine Sweeper Neon — Privacy Policy: `https://nawrasnasser.github.io/legal/mine-sweeper-neon/privacy.html`
- Mine Sweeper Neon — Impressum: `https://nawrasnasser.github.io/legal/mine-sweeper-neon/impressum.html`
