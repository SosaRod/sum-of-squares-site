# Sum of Squares website

A custom one-page Astro site for Sum of Squares.

## 1. Install

```bash
npm install
```

## 2. Run locally

```bash
npm run dev
```

Astro will print a local URL, normally `http://localhost:4321`.

## 3. Before publishing

Open `src/pages/index.astro` and replace:

- `YOUR_EMAIL_HERE` with your email address
- `https://example.com` in `astro.config.mjs` with your final domain
- any wording or portfolio examples you want to change

## 4. Build

```bash
npm run build
```

The production build will be placed in `dist/`.

## 5. Deploy to Cloudflare Pages

Connect the GitHub repository in Cloudflare Pages and use:

- Framework preset: Astro
- Build command: `npm run build`
- Build output directory: `dist`

