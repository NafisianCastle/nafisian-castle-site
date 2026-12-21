# Nafisian Castle website

Static company website: plain HTML, one CSS file and product screenshots, no build step. Product screens in `public/assets/shots` come from the Shopneel mockups, the Landlord demo tour and the Finance OS app (demo data).

All pages live in `public/`. `wrangler.jsonc` tells Cloudflare to serve that folder.

## Pages
- `index.html` home: products, services, contact prompt
- `products/shopneel.html`, `products/landlord.html`, `products/finance-os.html`
- `services.html`, `about.html`, `contact.html`, `privacy.html`
- `assets/style.css`, `assets/logo.svg`, `assets/shots/`, `favicon.svg`
- `404.html`, shown for any address that doesn't exist

## Search and AI search
- Every page has a canonical address on `https://nafisiancastle.com`, a title and description, social preview tags (`assets/og-image.png`) and schema.org data (organisation, website, each product as a software application, services, breadcrumbs, and the home page FAQ).
- Internal links have no `.html`, matching how Cloudflare serves the pages (`/about.html` redirects to `/about`).
- `robots.txt` allows all search engines and AI search crawlers and points to `sitemap.xml`.
- `llms.txt` is a short plain-text summary for AI tools. Google doesn't use it; other assistants may.
- When a page changes, update its `<lastmod>` in `sitemap.xml` and `dateModified` in the page's schema data.

## Before launch
- The contact address `hello@nafisiancastle.com` appears in the footer, contact and privacy pages. Change it if you pick another domain, and set the mailbox up before going live.
- Read the product facts against each product's own site (they were taken from shopneel.app, landlordsbd.com and finance-operating-system.vercel.app on 20 Dec 2026).

## Preview locally
    npx wrangler dev
then open the address it prints. (A plain file server works too, but links without `.html` won't open there.)

## Deploy on Cloudflare
1. In the Cloudflare dashboard open Workers & Pages, select Create application, then GitHub, and pick this repository.
2. Keep the project name `nafisian-castle-site` (it must match `name` in `wrangler.jsonc`), leave the build command empty, and select Save and Deploy.
3. In the new Worker, open Settings, then Domains & Routes, and add `nafisiancastle.com` and `www.nafisiancastle.com` as custom domains.

Any other static host works too: serve the `public/` folder.

## After launch
1. Redirect `www.nafisiancastle.com` to `nafisiancastle.com`: in Cloudflare open the domain, then Rules, then Redirect Rules, and add the "Redirect from WWW to root" template.
2. Add the site to Google Search Console (Domain property, verified with a DNS record in Cloudflare) and submit `https://nafisiancastle.com/sitemap.xml`.
3. Do the same in Bing Webmaster Tools, which can import from Search Console. Bing feeds ChatGPT search and Copilot.
4. Link to `https://nafisiancastle.com` from shopneel.app, landlordsbd.com and Finance OS, so search engines connect the products to the company.

