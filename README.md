# sanika-web

Personal site for [sanikabharvirkar.com](https://imsanika03.github.io) (or wherever this ends up pointing).

Plain static HTML — no build step, no framework. `index.html` is self-contained (inline CSS, inline JS for the cursor-following light effect, embedded images as base64). Open it directly in a browser or serve it with any static file server, e.g.:

```
python3 -m http.server 8000
```

Deployed via GitHub Pages directly from this branch's root — no build/CI required (`.nojekyll` disables GitHub's automatic Jekyll processing).
