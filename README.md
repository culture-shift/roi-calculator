# ROI Calculator

Culture Shift's workplace-harassment cost calculator. A single static page, no backend
and no database: the calculation runs in the browser, the lead is sent straight to
HubSpot's public Forms API, and the result is encoded in the share link.

## Files

- `public/index.html` — the whole app (markup, styles, logic, calculation)
- `wrangler.jsonc` — Cloudflare Workers static-assets config
- `public/_headers` — security headers served with the page

## Before it captures leads

Open `public/index.html`, find the `CONFIG` block near the top of the `<script>`, and paste the
two **public** HubSpot IDs (the same portal/form pair used on the marketing site):

```js
const HUBSPOT_PORTAL_ID = "";
const HUBSPOT_FORM_ID   = "";
```

Left blank, the calculator works but captures nothing. These IDs are public by design,
so they are safe in this repository. No database credentials or API keys belong here.

## Deploy (Cloudflare)

Static assets only, no server. Either:

- **Workers Builds (recommended):** connect this repo to a Worker in the Cloudflare
  dashboard (Workers & Pages → the Worker → Settings → Builds → Connect). Pushes to
  `main` build and deploy automatically.
- **Manual:** `npx wrangler deploy` from this folder.

## Notes

- Figures reproduce the previous calculator exactly (sourced from
  `Culture Shift - ROI Calculator v3.xlsx`). The underlying model assumptions are due a
  separate review.
- The fonts load from Google Fonts (DM Sans). To use the licensed Circular font, add the
  files and point `public/index.html` at them, then tighten `public/_headers` accordingly.
- For strict CSP without `'unsafe-inline'` on scripts, move the inline `<script>` into a
  separate `app.js` and update `public/_headers`.
