# Selvática Residences — Sales Suite

Backend dashboard for Selvática Residences (Prime PropTech). One static page, `index.html`, with five sections:

- **Sales** — sales value, progress gauge, commercial pipeline, monthly performance, global demand, acquisition channels
- **Advertising Intelligence** — ad investment, Google and Meta performance, campaigns, budget allocation, conversion funnel, landing pages
- **Inventory** — all 246 units on levels 7–34 (penthouses on 33 and 34) from the 15 Dec 2026 price list: matrix, floor plate, layout, interior and tower views, unit register, residence performance, pricing
- **Marketing** — asset tiles; Brochures opens the 38-page brochure viewer
- **Reports & Analytics** — sales evolution, sales by market, layout and channel, conversion funnel

Open `index.html` in a browser, or serve the folder (for example `python3 -m http.server`). Sections open by link: `#sales`, `#advertising`, `#inventory`, `#marketing`, `#reports`.

Files: `brochure/` holds the brochure pages, `plan_*.webp` the model floor plans, `int_*.webp` the interiors, `mk_*.webp` the marketing tiles.
