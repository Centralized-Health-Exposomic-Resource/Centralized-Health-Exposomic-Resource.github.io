# C-HER GitHub Pages

This repository contains the C-HER organization site, built with MkDocs Material and published through GitHub Pages.

## Local preview

```sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Open the local URL printed by MkDocs. Build the production site with `mkdocs build --strict`; the generated site is written to `site/`.

## GitHub Pages setup

In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. Pushes to `main` then build and deploy the site; pull requests run the strict build as a preview check.

The workflow uses the GitHub Pages artifact deployment actions. The published URL is `https://centralized-health-exposomic-resource.github.io/` when the repository is named `Centralized-Health-Exposomic-Resource.github.io` under the `Centralized-Health-Exposomic-Resource` organization.
