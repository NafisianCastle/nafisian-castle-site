# Nafisian Castle website

Static company website: plain HTML, one CSS file and product screenshots, no build step. Product screens in `public/assets/shots` come from the Shopneel mockups, the Landlord demo tour and the Finance OS app (demo data).

All pages live in `public/`. `wrangler.jsonc` tells Cloudflare to serve that folder.

## Pages
- `index.html` home: products, services, contact prompt
- `products/shopneel.html`, `products/landlord.html`, `products/finance-os.html`
- `services.html`, `about.html`, `contact.html`, `privacy.html`
- `assets/style.css`, `assets/logo.svg`, `assets/shots/`, `favicon.svg`

## Before launch
- The contact address `hello@nafisiancastle.com` appears in the footer, contact and privacy pages. Change it if you pick another domain, and set the mailbox up before going live.
- Read the product facts against each product's own site (they were taken from shopneel.app, landlordsbd.com and finance-operating-system.vercel.app on 20 Dec 2026).

## Preview locally
    python3 -m http.server 8000 -d public
then open http://localhost:8000

## Deploy on Cloudflare
1. In the Cloudflare dashboard open Workers & Pages, select Create application, then GitHub, and pick this repository.
2. Keep the project name `nafisian-castle-site` (it must match `name` in `wrangler.jsonc`), leave the build command empty, and select Save and Deploy.
3. In the new Worker, open Settings, then Domains & Routes, and add `nafisiancastle.com` and `www.nafisiancastle.com` as custom domains.

Any other static host works too: serve the `public/` folder.
