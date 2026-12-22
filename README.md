# reixkpuk.github.io

Portfolio site of Kacper Juchner (IT finance). Static HTML, no build step.

- `index.html` home page
- `it-cost-forecast.html` flagship case study (IT cost forecast for the imagined company Example Inc)
- `demo/` the forecast web app, built from github.com/reixkpuk/it-cost-forecast (`npm run build:web`, copy `web/dist/*`)
- `ai-cost-control.html` second case study (AI cost control)
- AI cost control Power BI gallery: `ai-cost-control.html` shows a section of report pages only when `img/ai-pbi-NN-name.webp` exist (`01-summary`, `02-spend`, `03-showback`, `04-units`, `05-agents`, `06-savings`, `07-net-benefit`, `08-investments`, `09-ifrs`); missing files are skipped and with none the section is removed. Convert the exported PNGs with `cwebp -q 82 -resize 1600 0 NN-name.png -o img/ai-pbi-NN-name.webp`.
- `ai-demo/` the AI cost control web app, built from github.com/reixkpuk/ai-cost-control (`npm run build:web`, copy `web/dist/*`)
- `img/` screenshots (WebP) from the web app and the Power BI report; `img/og-*.png` are the 1200×630 link previews (Open Graph) for the three pages, rendered from the pages' top screens
- `favicon.svg` site icon, `404.html` page shown for broken links

All company data shown is imagined (Example Inc). No real company data is used.

When replacing `demo/` with a new build, keep the "Back to portfolio" bar (`#pf-back`) in `demo/index.html`.
