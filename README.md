# cheeleong.dev

Source for Chee Leong's personal site and portfolio. The site is generated with Hugo.

## Requirements

- Go (Hugo is pinned as a Go tool in `go.mod` and run with `go tool hugo`)
- Node.js and pnpm (the version is pinned in `package.json`) for Tailwind CSS and HTML validation

Run `pnpm install` once after cloning.

## Commands

| Command | What it does |
| --- | --- |
| `make serve` | Builds the CSS and starts a local Hugo server |
| `make build` | Builds the CSS and writes a clean, minified site to `docs/` |
| `pnpm run check:html` | Validates the generated HTML in `docs/` |
| `make update` | Updates Hugo and its Go dependencies |
| `pnpm update --latest` | Updates the npm dev dependencies |

## Publishing

GitHub Pages serves the committed `docs/` directory. To publish, run `make build` and `pnpm run check:html`, then commit and push `docs/` along with the source changes.

## Layout

- `hugo.toml`: site settings, social links, communities, and projects
- `content/_index.md`: homepage introduction
- `layouts/`: site-level templates for `robots.txt`, `sitemap.xml`, and `llms.txt`
- `themes/simple/`: the site theme (see its README)
- `assets/css/main.css`: Tailwind source
- `static/`: files copied as-is into the site; `README.md` files here are excluded from the output
