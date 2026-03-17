# CLAUDE.md

## Project Overview

Personal GitHub Pages website for Suppanut Sriutaisuk (`suppanut.github.io`). This is a minimal static site originally scaffolded with R Markdown site generator (`_site.yml`).

## Repository Structure

```
/
├── index.html    # Main landing page — single-file site with embedded CSS
├── _site.yml     # R Markdown / Quarto site configuration (navbar, output settings)
└── CLAUDE.md     # This file
```

## Tech Stack

- **Static HTML + CSS** — single-file site with no external dependencies
- **GitHub Pages** deployment from the `master` branch (automatic)
- **R Markdown / Quarto** site config (`_site.yml`) exists but site is plain HTML

## Development

### Local Preview

To preview locally with Quarto:
```sh
quarto preview
```

Or simply open `index.html` in a browser for basic viewing.

### Deployment

Pushing to `master` automatically deploys to `https://suppanut.github.io` via GitHub Pages. No build step is required for plain HTML files.

## Site Design

- **Style**: Minimal and clean — whitespace-heavy, neutral palette, modern typography
- **Sections**: Hero, About, Projects, Resume (Experience, Education, Skills)
- **Responsive**: Mobile-friendly with a fixed navigation bar
- **Self-contained**: All CSS is embedded in `index.html` — no external stylesheets or JS

## Conventions

- No build system, package manager, or CI/CD pipeline is configured
- No testing or linting frameworks are in use
- Keep the site as a single `index.html` file unless complexity demands splitting
- All placeholder content (projects, experience, education) should be replaced by the user
- The `_site.yml` exists from an earlier R Markdown setup but is not actively used

## Key Notes for AI Assistants

- The site is intentionally simple — avoid introducing frameworks, build tools, or JS libraries
- When adding content, match the existing minimal aesthetic (CSS custom properties in `:root`)
- Placeholder text uses generic "Project One", "Job Title", etc. — prompt the user to customize
- Do not introduce build tooling unless explicitly requested
