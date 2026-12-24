# AGENTS.md

## Project overview

Canfly Amalgam is a Hugo site using the remote Northendlab theme through Go modules. Site configuration lives in `config.toml`; there are no checked-in layouts or theme files. Content is Markdown under `content/`, and tools listing data is in `data/tools.yml`.

## Commands

Run only when needed for the task:

- Local preview: `hugo server`
- Netlify-compatible build: `hugo --gc`
- Optional minified build: `hugo --gc --minify`

Do not commit generated `public/` or `resources/_gen/` output; both are ignored.

## Key files

- `config.toml` — site settings, menus, outputs, and theme parameters
- `content/` — posts, pages (`contact`, `search`, `tools`), and authors
- `data/tools.yml` — tool groups and entries
- `archetypes/default.md` — new content template
- `.forestry/` — Forestry CMS configuration and front matter templates
- `netlify.toml` — Netlify build command and pinned Hugo version
- `go.mod`, `go.sum` — remote theme dependency

## Conventions

- Preserve existing front matter fields and naming expected by Forestry templates.
- Keep `data/tools.yml` entries compatible with its `tools` → `tool` structure and keep image paths under `static/images/`.
- Prefer configuration, content, and data edits over theme overrides. If a layout override is necessary, document its purpose.
- Preserve authorship, theme attribution, and the MIT license in `LICENSE`.
- Do not edit images or other binary assets unless the task requires it.
- Report which verification commands were run, or state that none were run.
