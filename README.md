# Cue Plugin — Landing Page

The landing page for the Cue Claude Code plugin, built with Astro + Tailwind CSS.

Live at: https://mcdmag.github.io/cue

## Development

```sh
npm install
npm run build       # production build → ./dist/
npm run dev         # local dev server at localhost:4321
npx astro check     # type-check templates
```

## GitHub Pages Setup (one-time)

1. Go to the repo **Settings → Pages**
2. Set Source to **"GitHub Actions"**
3. Push a commit that touches `site/**` to `main` to trigger the first deployment

The `Deploy Landing Page` workflow (`.github/workflows/deploy-site.yml`) handles
build and deploy automatically on every push to `main` that modifies `site/` files.
