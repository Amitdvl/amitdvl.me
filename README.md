# amitdvl.me

Personal site for Amit Dvl, built with [Astro](https://astro.build/) and adapted from the Astro Paper starter.

## Stack

- Astro
- Tailwind CSS
- Pagefind search
- Dynamic OG image generation

## Local Development

```bash
npm install
npm run dev -- --host 0.0.0.0 --port 3003
```

The site will be available at `http://localhost:3003/`.

## Production Build

```bash
npm run build
npm run preview -- --host 0.0.0.0 --port 3003
```

## Content Structure

- Site metadata: `src/config.ts`
- Social links: `src/constants.ts`
- Blog posts: `src/data/blog`
- Project highlights: `src/data/projects.ts`
- About page: `src/pages/about.md`
- Work page: `src/pages/work.astro`

## License

MIT
