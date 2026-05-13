# getranse.com

The public website for [Ranse](https://getranse.com), an open-source email support inbox that runs on Cloudflare.

## Stack

- [Astro](https://astro.build/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Bun](https://bun.sh/)

## Development

Install dependencies:

```sh
bun install
```

Start the local development server:

```sh
bun run dev
```

Build the static site:

```sh
bun run build
```

Preview the production build:

```sh
bun run preview
```

## Project Structure

```text
src/pages/index.astro   Landing page
src/styles/global.css   Tailwind theme and global styles
public/                 Static assets
```

The production build is generated in `dist/`.
