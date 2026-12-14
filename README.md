# dtr-sample-og-card

> **FIXTURE for Docs That Run.** A tiny Open Graph card renderer, made to test one common gap in real READMEs: the steps work on a laptop that already has a browser's system libraries, and fail on a clean Linux machine.

Renders `card.html` to a 1200x630 PNG with Playwright.

## Setup

```bash
git clone https://github.com/richlira/dtr-sample-og-card ~/og-card && cd ~/og-card
npm install
npx playwright install chromium
```

## Render the card

```bash
node render.mjs card.html card.png
test -s card.png
```

MIT license.
