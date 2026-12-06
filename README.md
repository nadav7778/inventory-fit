# inventory-fit

A short Hebrew (RTL) questionnaire landing page for owners of building-materials stores. It checks whether an inventory management system fits the way a store works today, and collects the answers so the owner can get a call back.

**Live page:** https://nadav7778.github.io/inventory-fit/

## What it does

The page opens with a one-line pitch and a small illustrative stock table, then walks the visitor through four questions, one per screen:

1. How inventory is managed today (POS / accounting software, Excel, paper and memory, another ERP)
2. Roughly how many SKUs the store carries
3. Where the stock sits (one store, store plus warehouse or yard, several branches)
4. What is most frustrating about inventory today (free text)

After the questions, the visitor leaves a name, a phone number and a preferred time for a 10-minute call. If sending fails, the answers are kept and can be sent again or forwarded over WhatsApp.

## How it is built

- A single static `index.html` with inline CSS and JavaScript. No framework and no build step.
- Self-hosted Rubik fonts (Hebrew and Latin subsets) in `fonts/`, so the page loads no third-party assets.
- Answers are posted as JSON to a Google Apps Script web app.
- Hosted on GitHub Pages.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

| Path | Purpose |
|---|---|
| `index.html` | The whole page: markup, styles and questionnaire logic |
| `fonts/` | Rubik font files |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
