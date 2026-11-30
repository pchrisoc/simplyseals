# SimplySeals — The Lucky Flipper

A free, retro pinniped slot machine. No backend, accounts, money or API keys.

## Deploy
Enable Settings → Pages → Deploy from a branch → main → / (root). The expected project URL is https://pchrisoc.github.io/simplyseals/ . To use a custom domain, configure Pages and DNS separately.

## Media
The browser discovers images, GIFs and videos through Wikimedia Commons' public API. The catalog grows as results arrive; actual count and tier availability depend on the API and its results. No fixed thousand-item catalog or curated meme library is bundled. Each reveal links to the original file and license. Cuteness uses title keywords, not visual analysis. Target odds are 55/25/13/5/1.8/0.2 percent; available tiers are normalized.

## Run locally
Serve the repository with `python3 -m http.server 8000` and open http://localhost:8000.

Sound is generated with Web Audio; reduced motion is supported. Collection statistics stay in localStorage.
