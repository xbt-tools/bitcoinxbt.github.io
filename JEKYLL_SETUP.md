# Bitcoin XBT: Jekyll setup and deployment

The site at <https://bitcoinxbt.org/> is built with Jekyll. All 15 pages use
`_layouts/default.html`, which includes the same navigation, network-status
banner, and footer everywhere, including `/safety/` and `/tbd/` (Coming Soon).

## Shared files

| Purpose | File |
|---|---|
| Navbar markup, dropdown layout, Overview/About links | `_includes/navbar.html` |
| Links used in **both** navbar dropdowns and footer columns | `_data/navigation.yml` |
| Site-wide footer structure and text | `_includes/footer.html` |
| Logo and website name in the header | `_includes/brand.html` |
| Shared network status banner | `_includes/network-banner.html` |
| Shared head, CSS link, favicon, metadata | `_includes/head.html` |
| One shared page layout | `_layouts/default.html` |
| Site settings and public URL | `_config.yml` |

**To change a link in Learning or Resources:** edit `_data/navigation.yml`
once. It automatically updates the dropdown and footer across all 15 pages when
Jekyll rebuilds. To change how the navbar or footer looks, edit their include
files. There are no footer variants and no Coming Soon-specific layout.

## Local development

Install a compatible Ruby and Bundler. Then open a terminal in the website's
root directory (the folder with `_config.yml` and `Gemfile`) and run:

```sh
bundle install
bundle exec jekyll serve
```

Preview at <http://localhost:4000/>. Jekyll writes generated output to `_site/`.
Do not edit or commit `_site/`; `.gitignore` excludes it.

Build without starting the preview server:

```sh
bundle exec jekyll build
```

## GitHub Pages deployment

1. Keep the repository's existing `.git` directory and back up your files.
2. Copy the updated site contents into the **publishing root** of the repo.
3. Delete these four obsolete files from the repository if they already exist:
   - `_data/footers.yml`
   - `_layouts/coming-soon.html`
   - `_includes/coming-soon-header.html`
   - `_includes/coming-soon-footer.html`
4. Commit and push to the publishing branch, usually `main`.
5. In Settings > Pages, use **Deploy from a branch** with that branch and
   `/(root)` (or ensure a custom Actions workflow runs Jekyll).
6. Retain `CNAME` with `bitcoinxbt.org` and confirm that GitHub Pages is
   configured for that domain.
7. Verify the site and the Coming Soon pages after publishing.

Never add `.nojekyll` in the publishing root: that would prevent Jekyll from
processing your includes. Don't upload `_site/` when using branch-based builds.

## Page editing

Each HTML page has YAML front matter at the top, for example:

```yaml
---
layout: default
title: Bitcoin XBT | Network Reference
description: Independent technical reference for Bitcoin XBT.
robots: index, follow
---
```

Page content appears after the closing `---`. The two Coming Soon pages use
`layout: default` plus `body_class: coming-soon-page` to preserve their content
styling. Their `robots: noindex, follow` settings are retained.

The `files/` folder contains original downloadable documents and logos.
`safety/index.txt` is an old exported HTML snapshot, so it is deliberately
excluded from Jekyll's published output. It remains in the source archive.
