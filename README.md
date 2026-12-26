# melon

Static feature-grid layout. Entry: [practice-startkit/index.html](practice-startkit/index.html), styling: [practice-startkit/styles/main.css](practice-startkit/styles/main.css).

## Preserve readable text when the font is unavailable

The entry page requests Roboto from Google Fonts, while the body in `main.css` declares only `font-family: 'Roboto'` without a generic fallback. Block the external font request in a local preview and compare title and feature-card wrapping. If adapting for offline use, provide a documented, licensed local font or an explicit sans-serif fallback so the visual layout does not depend on one network resource.
