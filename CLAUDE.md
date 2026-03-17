# CLAUDE.md

## Project Overview

Personal GitHub Pages website for Suppanut Sriutaisuk (`suppanut.github.io`). This is a minimal static site originally scaffolded with R Markdown site generator (`_site.yml`).

## Repository Structure

```
/
├── index.html    # Main landing page (static HTML)
├── _site.yml     # R Markdown / Quarto site configuration (navbar, output settings)
└── CLAUDE.md     # This file
```

## Tech Stack

- **Static HTML** served via GitHub Pages
- **R Markdown / Quarto** site configuration (`_site.yml`) for navbar and layout
- **GitHub Pages** deployment from the `master` branch (automatic)

## Development

### Local Preview

To preview locally with Quarto:
```sh
quarto preview
```

Or simply open `index.html` in a browser for basic viewing.

### Deployment

Pushing to `master` automatically deploys to `https://suppanut.github.io` via GitHub Pages. No build step is required for plain HTML files.

## Conventions

- No build system, package manager, or CI/CD pipeline is configured
- No testing or linting frameworks are in use
- Keep the site structure flat (output directory is root `/`)
- The `_site.yml` navbar config references `footer.html` which does not currently exist

## Key Notes for AI Assistants

- This is an extremely minimal repository — avoid over-engineering changes
- Any new pages should be added as HTML files in the root directory and linked in `_site.yml` navbar
- Do not introduce build tooling unless explicitly requested
