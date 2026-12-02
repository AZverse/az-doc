# AZverse API Docs

Public API documentation for AZverse Spot and Futures, built with [Docusaurus 3](https://docusaurus.io/).
Available in English, 简体中文 (`zh-CN`) and 繁體中文 (`zh-HK`).

> This repository is a mirror that AZverse syncs periodically from its internal source.
> Issues are welcome; pull requests will not be merged here.

## Requirements

- Node.js **20 or later**

## Run locally

```bash
npm install
npm start                      # English, http://localhost:3000
npm start -- --locale zh-CN    # Simplified Chinese
npm start -- --locale zh-HK    # Traditional Chinese
```

## Build

```bash
npm run build    # static site for all locales -> dist/
npm run serve    # preview the production build
```

The `dist/` directory can be deployed to any static hosting service.

## Deploy under your own domain

The site URL and base path are read from environment variables at build time:

| Variable | Default | Example |
|----------|---------|---------|
| `SITE_URL` | `https://app.azverse.net` | `https://docs.example.com` |
| `SITE_BASE_URL` | `/az-docs/` | `/` |

```bash
SITE_URL=https://docs.example.com SITE_BASE_URL=/ npm run build
```

Other site settings (title, logo, navbar) live in `docusaurus.config.js`.

## Stay up to date

Click **Sync fork** on GitHub, or pull from upstream:

```bash
git remote add upstream https://github.com/AZverse/az-doc.git
git pull upstream main
```

History on `main` is linear and never force-pushed, so your fork can always merge upstream changes.
