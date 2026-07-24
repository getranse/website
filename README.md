# getranse.com

Source for **[getranse.com](https://getranse.com)** — the marketing site for
[Ranse](https://github.com/getranse/ranse), the open-source, Cloudflare-native shared inbox
for support teams.

Built with [Astro](https://astro.build) + [Tailwind CSS](https://tailwindcss.com) and deployed
as a fully static site on Cloudflare. Static output only — there is no SSR adapter and no
runtime network calls.

## Run locally

```bash
bun install
bun run dev       # http://localhost:4321
```

Other scripts:

```bash
bun run build     # static build into dist/ (includes sitemap)
bun run preview   # preview the built site
```

## Project structure

```text
src/pages/index.astro   Landing page
src/styles/global.css   Tailwind theme and global styles
public/                 Static assets
```

The production build is generated in `dist/`.

## Deployment (Cloudflare)

- **Build command:** `bun run build`
- **Output directory:** `dist`
- **Node version:** 22.12 or newer

## Contributing

See [CLAUDE.md](CLAUDE.md) for conventions. Product claims on the landing page must match what
[getranse/ranse](https://github.com/getranse/ranse) actually ships. The app repo's
[CONTRIBUTING.md](https://github.com/getranse/ranse/blob/main/CONTRIBUTING.md),
[SECURITY.md](https://github.com/getranse/ranse/blob/main/SECURITY.md), and
[Code of Conduct](https://github.com/getranse/ranse/blob/main/CODE_OF_CONDUCT.md) apply here too.
