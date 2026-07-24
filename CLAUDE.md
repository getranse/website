# CLAUDE.md

Guidance for AI coding assistants (and humans) working in this repo.

## What this is

Source for **[getranse.com](https://getranse.com)** — the marketing site for
[Ranse](https://github.com/getranse/ranse), the open-source, Cloudflare-native shared inbox
for support teams. Built with [Astro](https://astro.build) + Tailwind CSS 4, deployed as a
fully static site on Cloudflare. No SSR adapter, no runtime network calls, no analytics
scripts.

## Hard rules

1. **Static output only.** Do not add an SSR adapter, server endpoints, or client-side data
   fetching.
2. **≤ 100 lines per file.** Split pages into components under `src/components/` before
   hitting the limit. (`index.astro` predates the rule — shrink it, don't grow it.)
2. **Conventional Commits** (`type(scope): subject`), one focused change per commit.
3. **No AI authorship.** Never add Claude, Copilot, or any AI tool as a commit author or
   `Co-Authored-By` trailer.
4. **Product claims must match the app.** Feature copy on the landing page must describe what
   [getranse/ranse](https://github.com/getranse/ranse) actually ships — check its README and
   docs/roadmap.md before adding or changing claims.
5. **Keep it lean.** Tailwind via the Vite plugin, system-safe fonts, no component frameworks
   unless a page genuinely needs interactivity.

## Layout

```text
src/pages/index.astro   Landing page
src/styles/global.css   Tailwind theme and global styles
public/                 Static assets (favicon, og image)
```

## Workflow

```bash
bun install
bun run dev       # http://localhost:4321
bun run build     # static build into dist/
bun run preview   # preview the production build
```

Run `bun run build` before pushing — CI fails the PR if the build breaks.
