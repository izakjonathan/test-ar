# Adventure Roulette

Production-grade standalone mobile web app built with Next.js App Router, TypeScript, Tailwind CSS, Framer Motion, Zustand, custom PWA service worker, and API-routed nearby place lookup.

## Architecture

- `/app`: App Router pages and route handlers.
- `/app/api/adventure`: server-only adventure generation endpoint. UI never calls Overpass directly.
- `/components`: mobile app UI, system providers, and reusable glass components.
- `/lib/state`: Zustand app state, geolocation, generation flow, local persistence hooks.
- `/lib/api`: client API wrapper with timeout handling.
- `/lib/storage`: localStorage abstraction.
- `/styles`: Liquid Glass UI system and iOS viewport hardening.
- `/public`: manifest, service worker, app icons, cinematic background.

## PWA

The app includes a single custom service worker at `/public/sw.js`, a manifest, Apple touch icon, maskable icons, offline fallback, cache versioning, and an update-ready toast.

## iOS viewport strategy

`ViewportProvider` maintains `--app-height` using `visualViewport.height` with resize, scroll, and orientation listeners. The app shell is fixed and uses safe-area env vars to prevent white gaps around the notch, Dynamic Island, and bottom home indicator.

## Place architecture

The browser posts generation requests to `/api/adventure`. The route handler queries Overpass with timeout protection, converts results into typed adventures, filters recent IDs, and falls back gracefully if location or the external API fails.

## Local development

```bash
npm install
npm run build
npm run dev
```

## Vercel

Import the repository in Vercel as a Next.js project. Use default settings:

- Framework preset: Next.js
- Build command: `npm run build`
- Install command: `npm install`
- Output directory: leave empty
