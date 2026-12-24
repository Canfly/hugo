# Canfly Amalgam

Hugo starter site based on the [Northendlab theme](https://github.com/themefisher/northendlab-hugo) by [Themefisher](https://themefisher.com/). The site is configured for Forestry content editing and Netlify builds.

[![Hugo](https://img.shields.io/badge/Hugo-0.74.3%20(Netlify)-blue)](netlify.toml)
[![Theme: Northendlab](https://img.shields.io/badge/theme-Northendlab-informational)](https://github.com/themefisher/northendlab-hugo)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

![Homepage preview](./images/preview.png)

## Requirements

- Git and a GitHub, GitLab, or Bitbucket account
- Hugo (Netlify pins `0.74.3` in `netlify.toml`; Forestry settings use `0.79.0` with a `0.75.1` preview build)

## Local development

```bash
hugo server
```

The production build command configured for Netlify is:

```bash
hugo --gc
```

Publish directory: `public`.

## Content and structure

- `config.toml` — site title, menus, parameters, and theme settings
- `content/` — posts, contact page, search page, tools page, and author entries
- `data/tools.yml` — tools directory data with image paths under `static/images/`
- `.forestry/` — Forestry CMS sections and front matter templates
- `go.mod` / `go.sum` — remote theme dependency (`northendlab-hugo`)

## Content management

This project is preconfigured for [Forestry](https://forestry.io), a Git-based CMS. Its settings are in `.forestry/settings.yml`; changes saved through Forestry are committed to Git and can trigger a Netlify deployment when the repository is connected.

## Deployment

Netlify build settings are defined in `netlify.toml`:

1. Build command: `hugo --gc`
2. Publish directory: `public`
3. Hugo version: `0.74.3`

Connect the repository to Netlify to deploy on pushes or CMS saves.

## Credits and license

Northendlab is developed by Themefisher. This project is licensed under the [MIT License](LICENSE), copyright © 2020 forestry.io.
