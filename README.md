# AI `robots.txt` Generator & Validator

A zero-dependency Node.js CLI (`>=18`) to generate and lint `robots.txt` files for the AI search era (AEO/GEO).

## Features
- **3 Clear Presets:**
  - `allow-all-ai` — Allows both AI search/citation bots (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Bingbot`) and training crawlers (`GPTBot`, `ClaudeBot`, `Google-Extended`, `CCBot`).
  - `search-only` — Allows AI search & citation bots while blocking model training crawlers.
  - `strict-block-ai` — Blocks all listed AI crawlers.
- **Syntax & Policy Linter:** Catches common `robots.txt` mistakes (directives before `User-agent`, missing `/` in paths, non-absolute `Sitemap` URLs, or accidental wildcard `Disallow: /`).

## Usage

Generate a `search-only` `robots.txt`:

```bash
node index.mjs generate --preset search-only --sitemap https://example.com/sitemap.xml
```

Validate an existing `robots.txt`:

```bash
node index.mjs validate ./robots.txt
```

## Author
**Natalia Mikhailova** — Senior Product Manager (Growth, Web Strategy & AI) · [LinkedIn](https://www.linkedin.com/in/natalia-mikhailova/)
