# VMB-docs

Documentation site for [VrMocapBox](https://github.com/DrEgg/VrMocapBox) (VMB), a Windows desktop app that receives VR and motion capture tracking data and forwards it to other apps.

The site is built with [Hugo](https://gohugo.io/) and the [OINK](https://github.com/pgsty/oink) theme, which is pulled in as a Hugo Module. It is bilingual (English and 简体中文).

The theme uses the `github` preset (set in `hugo.yaml` under `params.ui.preset`).

## Icons

Icons live in `static/`. The source image is `static/img/vmb-icon.png`. The favicon files (`favicon.ico`, `favicon-32x32.png`, `favicon-192x192.png`, `apple-touch-icon.png`) and the navbar logo (`static/img/vmb-icon-256.png`) are generated from it.

## Outputs

Each page has a Markdown copy next to its HTML output (`index.md`). The site also emits `/llms.txt`.

## Requirements

- [Hugo](https://gohugo.io/installation/) (extended edition)
- [Go](https://go.dev/dl/) for Hugo Modules

## Local preview

```sh
hugo server
```

Then open the URL printed in the terminal (usually http://localhost:1313/).

## Deployment

Pushes to `main` build the site and deploy it to GitHub Pages via `.github/workflows/github-pages.yaml`. In the repository settings, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
