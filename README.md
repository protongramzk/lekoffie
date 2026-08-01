# lekoffie

A Simple Snippet Vault.

lekoffie is a small web app for storing, organizing, and quickly accessing code snippets. It uses a modular HTML/CSS/JavaScript structure and includes a basic Progressive Web App (PWA) setup so the app can be installed to desktops and mobile devices.

## Features

- Save and categorize code snippets
- Search and filter snippets
- Lightweight, modular frontend (HTML + ES modules + scoped CSS)
- Basic PWA support (web app manifest, service worker, offline caching)

## Project structure (recommended)

Use a modular layout to keep the app maintainable:

- index.html                — app shell, imports modules
- /src/
  - /css/
    - base.css
    - components/
      - snippet-card.css
      - modal.css
  - /js/
    - main.js               — bootstraps the app, registers service worker
    - app.js                — central app state and routing
    - api.js                — storage layer (IndexedDB / localStorage)
    - components/
      - snippetCard.js      — ES module for snippet card UI
      - snippetList.js
      - modal.js
  - /icons/
    - icon-192.png
    - icon-512.png
- manifest.webmanifest      — web app manifest
- service-worker.js        — service worker for caching & offline support
- README.md

Keep each UI component self-contained: HTML templates (or template literals) + a scoped CSS file + a JS module that exports an initialization function.

## Modular HTML / JS / CSS tips

- HTML
  - Keep index.html minimal: just the app shell and an element that becomes the app root (e.g., <div id="app"></div>).
  - Load the main JS module with: <script type="module" src="/src/js/main.js"></script>

- JavaScript (ES modules)
  - Use small modules with a single responsibility.
  - Export functions or classes rather than relying on globals.
  - Example: src/js/components/snippetCard.js

- CSS
  - Organize by purpose: variables, base, layout, components.
  - Consider using CSS custom properties for theming.
  - Keep component CSS files small and import them from a top-level CSS when building, or load them via JS-inserted shadow DOM styles for isolation.

## Basic PWA setup (installable)

1. Web App Manifest

Create a file `manifest.webmanifest` in the site root and include it from index.html:

```html
<link rel="manifest" href="/manifest.webmanifest">
<meta name="theme-color" content="#0d6efd">
```

A minimal manifest:

```json
{
  "name": "lekoffie",
  "short_name": "lekoffie",
  "description": "A Simple Snippet Vault",
  "start_url": "/index.html",
  "display": "standalone",
  "scope": "/",
  "theme_color": "#0d6efd",
  "background_color": "#ffffff",
  "icons": [
    { "src": "/src/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/src/icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

2. Service Worker

Register a service worker from your main JS module (e.g., src/js/main.js):

```js
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/service-worker.js')
      .then(reg => console.log('SW registered', reg))
      .catch(err => console.error('SW registration failed', err));
  });
}
```

A minimal service-worker.js (cache-first for static assets):

```js
const CACHE_NAME = 'lekoffie-v1';
const ASSETS_TO_CACHE = [
  '/',
  '/index.html',
  '/src/js/main.js',
  '/src/css/base.css',
  '/manifest.webmanifest',
  '/src/icons/icon-192.png',
  '/src/icons/icon-512.png'
];

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME).then(cache => cache.addAll(ASSETS_TO_CACHE))
  );
  self.skipWaiting();
});

self.addEventListener('activate', event => {
  event.waitUntil(
    caches.keys().then(keys => Promise.all(
      keys.filter(k => k !== CACHE_NAME).map(k => caches.delete(k))
    ))
  );
  self.clients.claim();
});

self.addEventListener('fetch', event => {
  const req = event.request;
  if (req.method !== 'GET') return;
  event.respondWith(
    caches.match(req).then(cached => cached || fetch(req))
  );
});
```

Notes:
- Use HTTPS in production (required for service workers and installability on most browsers).
- Ensure icons are valid and referenced in the manifest.
- The `start_url` and `scope` control where the app can be launched from. Use `/` and `/index.html` for single-page apps.

3. Testing installability

- Serve the site over HTTPS or use localhost for development.
- Open Chrome DevTools > Application > Manifest to check for errors.
- In Chrome/Edge, a `beforeinstallprompt` may appear or the install option will show in the address bar. On desktop, check the install button (⤓ or + icon) in the address bar.

4. Optional: handle the beforeinstallprompt event

```js
let deferredPrompt;
window.addEventListener('beforeinstallprompt', (e) => {
  e.preventDefault();
  deferredPrompt = e; // show your own install UI and call deferredPrompt.prompt()
});
```

## Storage and offline considerations

- For client-only apps, use IndexedDB (via idb library) to store snippets.
- Sync with remote backend (optional) when online; queue changes while offline.

## Deployment

- Build static assets and serve them from a static host with HTTPS (GitHub Pages, Netlify, Vercel, etc.).
- Verify registeration of the service worker and presence of the manifest.

## Contributing

Contributions welcome. Open issues and PRs for feature requests or fixes.

---

If you want, I can also add example files (manifest.webmanifest, service-worker.js, and a simple main.js) to the repo—tell me and I'll create them.
