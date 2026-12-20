# Nafisian Castle website

Static company website: plain HTML and one CSS file, no build step.

## Pages
- `index.html` home: products, services, contact prompt
- `products/shopneel.html`, `products/landlord.html`, `products/finance-os.html`
- `services.html`, `about.html`, `contact.html`, `privacy.html`
- `assets/style.css`, `assets/logo.svg`, `favicon.svg`

## Before launch
- The contact address `hello@nafisiancastle.com` appears in the footer, contact and privacy pages. Change it if you pick another domain, and set the mailbox up before going live.
- Read the product facts against each product's own site (they were taken from shopneel.app, landlordsbd.com and finance-operating-system.vercel.app on 20 Dec 2026).

## Preview locally
    python3 -m http.server 8000
then open http://localhost:8000

## Deploy
Any static host works. On Vercel: import the repo, framework "Other", no build command, output directory `.`. Then add your domain under Project > Domains.
