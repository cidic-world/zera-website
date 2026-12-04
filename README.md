# Zerash static website

Five responsive pages: Home (`index.html`), Products, Solutions, About and Contact.

## Preview
Open `index.html` in a browser. No build step, package manager or server is required.

## Free hosting — GitHub Pages
1. Create a GitHub repository and upload the contents of this folder to its root.
2. Open repository **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the URL.

Cloudflare Pages also supports free static hosting: connect the repository, choose no framework, leave the build command blank and use the repository root as the output directory.

## Before publishing
- Confirm or replace `hello@zerash.com` in `contact.html` and `assets/main.js`.
- Add official domain, social links, store links and confirmed product descriptions.
- Product status wording is intentionally cautious; update it only when the relevant extension is ready.
- The contact form uses `mailto:` and does not store submissions. For a server-backed form, connect a form service or backend.
- Zerash is described as independent and not affiliated with Google.
- Add a privacy policy and terms page before collecting personal data or launching products that need them.

## Structure
`index.html`, `products.html`, `solutions.html`, `about.html`, `contact.html`, `assets/styles.css`, `assets/main.js`, `assets/favicon.svg`.
