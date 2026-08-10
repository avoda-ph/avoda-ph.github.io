# AGENTS.md — Avoda website

## What this is

**Avoda** — Astro static site for a community directory of Christian /
faith-community businesses and professionals (Philippines-first). Unofficial
and community-run — not operated by any church, school, or denomination.

This repo (`avoda-ph/avoda-ph.github.io`) is the `website` submodule of
[avoda-ph/avoda-workspace](https://github.com/avoda-ph/avoda-workspace). Prefer
opening the workspace for cross-cutting work (infra, mocks, site).

Brand lock: [BRAND.md](./BRAND.md). Product name is **Avoda**; audience is the
broader faith community (not one church/school network); project stays
unofficial.

## Hard constraints

- Follow `COMMUNITY_RULES.md` and `BRAND.md`
- Never add official church / school / org logos or design elements without
  permission
- **Logo is wordmark only** — live site uses **Baskervville 600** text
  (`public/fonts/Baskervville-600.ttf`); Soft Title SVGs in `public/brand/` are
  archive/reference. No icon mark in nav or hero
- **Never render Hebrew script** in UI, logos, mocks, or copy; explain meaning
  in English only
- Do not build product/service catalog features
- Keep listings community-gated; site remains publicly browsable
- Do not rename the product away from **Avoda** without Bryan’s go
- Do not reintroduce MGC-only (or any single-org) framing on public surfaces
- Prefer syncing brand assets from workspace `branding/2026/` (Drive source)

## Useful commands

```bash
npm install
npm run dev
npm run build
```

## Content

- Categories: `src/content/categories/`
- Businesses: `src/content/businesses/` (reference category by slug)
- `community` tags on businesses are free-form labels (church, alumni network,
  workplace fellowship, etc.) — not a fixed org enum

## Analytics

`PUBLIC_PLAUSIBLE_DOMAIN` enables Plausible in `src/components/Analytics.astro`.
