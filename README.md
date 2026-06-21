# EV Charge Calc

A single-page EV charging calculator for the BMW i4 (and any EV — just adjust the battery size). Estimates charging time, cost, percentage, and range/efficiency, with Hong Kong charging-operator presets. English / 繁體中文 toggle.

Everything runs client-side. No backend, no database. Chart.js is loaded from a CDN.

## Features

- Charging operator presets (Cornerstone, Jove, Shell, Asgard, mall chargers, AIRSIDE) that set speed + price together
- Separate **charge limit** (car's hard stop) and optional **target**
- Charge curve graph with a time scrubber, plus a limit marker line
- Tables: results by charging time and by spend
- Mileage tab: range, efficiency (kWh/100km), and cost per km
- Language switch: EN / 中文

## Run locally

Just open `index.html` in a browser. No build step.

Optionally, serve it with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

This is a static site — host it anywhere:

- **GitHub Pages**: push this repo, then Settings → Pages → deploy from the `main` branch root.
- **Cloudflare Pages / Netlify**: connect the repo (no build command, output dir = `/`) or drag-and-drop the folder.

## License

MIT — see `LICENSE`.
