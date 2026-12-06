# Ameesha Shonali Perera — Portfolio

Static Astro (TypeScript + vanilla CSS) modeling portfolio configured for static output (`dist/`) on Cloudflare Pages.

## Asset Management (`import.meta.glob`)

- **Portfolio stills**: Drop images into `src/assets/portfolio/` (organized by shoot folder or directly at root). All `.jpg`, `.jpeg`, `.png`, `.webp`, and `.avif` files are automatically discovered via `import.meta.glob`, converted to WebP via Astro's `<Image />` / `getImage`, and indexed `01`, `02`, `03`...
- **Digitals**: Drop natural-light/casting shots into `src/assets/digitals/`.
- **Video reels**: Drop `.mp4`, `.webm`, or `.mov` clips into `src/assets/videos/`.
- **Comp card**: Place `comp-card.pdf` at either `public/comp-card.pdf` or `public/assets/comp-card.pdf`. When present, the **Download Comp Card** button appears automatically; when absent, it stays hidden.

## Commands

```bash
npm run dev      # Start local dev server
npm run check    # Run Astro + TypeScript checks
npm run build    # Build static WebP-optimized site to ./dist
npm run preview  # Preview built static site locally
```

## Cloudflare Pages Deployment

- **Build command**: `npm run build`
- **Build output directory**: `dist`
- **Node version**: `22.x`
