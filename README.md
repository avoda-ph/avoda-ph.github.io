# Avoda website

Astro static site for **Avoda** — the unofficial community marketplace for
Christian professionals and businesses (Philippines-first).

**Canonical workspace:** [avoda-ph/avoda-workspace](https://github.com/avoda-ph/avoda-workspace)  
**Public URL (interim):** https://avoda.hvn.ph

> Successor to `bryanchug/unofficial-mgc-community-marketplace` (discontinued).

See [BRAND.md](./BRAND.md) and [COMMUNITY_RULES.md](./COMMUNITY_RULES.md).

## Community rules (summary)

1. Listings are for people in the **Christian / faith community** who share
   Avoda’s work-as-worship posture (community-verified).
2. **Anyone** may access / browse the site.
3. Use **original Avoda visuals** only — do not borrow official church, school,
   or org logos without permission.

## Features

- Category index of business / professional categories
- Per-category pages with businesses sorted **A–Z**
- Per-business pages with optional **outlink**
- **Plausible Analytics** via `PUBLIC_PLAUSIBLE_DOMAIN`

## Out of scope

- Cataloging specific products or services

## Stack

- [Astro](https://astro.build/) (static)
- Markdown content collections under `src/content/`
- Deployed to GitHub Pages via `.github/workflows/deploy.yml`

## Local development

```bash
npm install
npm run dev
```

Build:

```bash
npm run build
npm run preview
```

## Adding content

### Category

Create `src/content/categories/<slug>.md`:

```md
---
title: Food & Beverage
description: Cafés, catering, baked goods, and other food businesses.
order: 1
---
```

### Business

Create `src/content/businesses/<slug>.md`:

```md
---
name: Example Business
category: food-and-beverage   # must match a category slug
summary: One-line description
community:
  - Local church community
website: https://example.com   # optional outlink
contact: hello@example.com     # optional
location: Metro Manila         # optional
owner: Jane D.                 # optional
---

Longer notes for the business page (optional).
```

`community` is one or more free-form labels (church, alumni network, workplace
fellowship, etc.). Prefer warm, specific tags over a fixed org enum.

## Analytics

Set `PUBLIC_PLAUSIBLE_DOMAIN` to your Plausible site domain (see `.env.example`).
When unset, no analytics script is injected.

## Branding note

Product name is **Avoda**. Use original visuals only. Do not copy official
church, school, or org marks into this repo or the live site without permission.
