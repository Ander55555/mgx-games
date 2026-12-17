# HammerHead Games

A web game site built with [SvelteKit](https://kit.svelte.dev) and Svelte 5. It has a game library, a page for playing each game, and Privacy Policy, Terms of Service and DMCA pages.

## Run it

You need [Node.js](https://nodejs.org) and [pnpm](https://pnpm.io).

```bash
pnpm install
pnpm dev          # start a local server with live reload
pnpm build        # build for production
pnpm preview      # preview the production build
pnpm format       # format the code with Prettier
```

## Layout

| Path | What it is |
|---|---|
| `src/routes/` | Pages: home, `play/`, `privacy-policy/`, `terms-of-service/`, `dmca/` |
| `src/lib/components/` | Reusable Svelte components |
| `src/lib/data/` | Game data |
| `src/lib/assets/` | Images and other assets used by the code |
| `static/games/` | The game files, served as they are |
| `static/images/` | Game cover images |
| `static/` | Also `robots.txt`, `sitemap.xml`, `ads.txt` and the favicon |

The project uses `@sveltejs/adapter-auto`, so it can be deployed to Vercel, Netlify or Cloudflare Pages without changes.

The game files make this repo large (about 1.3 GB), so the first clone takes a while.
