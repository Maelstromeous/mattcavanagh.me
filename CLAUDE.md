# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

`mattcavanagh.me`: my personal portfolio site. Public repo, public site, and for many people the
first thing of mine they see. Two pages: a landing page and a portfolio grid. No user data, no
forms, no database, no backend logic. It is a static site served by Vercel.

**Status (December 2026):** the old PHP/Twig/LESS/Grunt stack, its Docker provisioning and its CI
have been removed. The live site is a plain static copy of the two pages in `static/`, served by
Vercel with no build step. A Vue 3 + Tailwind rebuild is still planned; the review and plan live in
`docs/` (`docs/review-2026-09.md`, `docs/migration-plan.md`) and describe the old stack as it was.

## Current architecture

```
static/
  index.html, portfolio.html   the two pages, rendered once from the old Twig templates
  vercel.json                  clean URLs and security headers
  assets/css/main.css          compiled CSS (no LESS source any more; edit this file directly)
  assets/js/                   jQuery: tooltips, Bootstrap tabs, Masonry grid, hover-scroll previews
  assets/vendor/               Bootstrap 3.3.7, Font Awesome 5.12.1, jQuery 3.1.1 (vendored)
  assets/img/                  favicons, tech logos, aws/ logos, portfolio/previews
```

There are no package manifests in the repo. After adding or removing files in `static/`, check
`git ls-files static` (not the disk) against what the pages and CSS reference.

## Conventions

- **No vast departure from the current look.** The rebuild uses Tailwind CSS, so minor visual
  drift is accepted; a redesign is not. Compare against the live site, not against taste.
- Package manager for the new stack is `pnpm`. Tooling mirrors my other Vue repos
  (`satisfactory-factories/web`, `dignityofwar/albionroads/web/client`): Vite, vue-tsc, ESLint via
  neostandard, Tailwind, Vitest.
- Public repo: no infrastructure addresses, hostnames or webhook URLs anywhere in the repo, PR
  bodies included. `provisioning/secrets.yml` is an Ansible vault; never open it.
- Copy on the site is public-facing: no em dashes, no "it's not X, it's Y" phrasing.
- Memories live in `.claude/memory/` and are committed. Write them for a stranger to read.
