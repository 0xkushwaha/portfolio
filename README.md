# Ayush Kushwaha | Portfolio

ML engineer portfolio, built as a single static page. The first screen is the summary for recruiters, next to a live three.js field: the sound wave of the name, which walks through each result and draws it. The palette (paper, ink, cobalt) matches Venlark. A pause button stops all motion, and visitors with reduced motion get a still page.

**Live:** https://0xkushwaha.github.io/portfolio/

## Files
- `index.html` : the whole site (HTML, CSS, JS in one file, three.js and Motion load from jsDelivr and the font from Google Fonts; without it, a flat wave shows)
- `assets/` : Venlark screenshot and one SAR-to-optical result pair
- `Ayush_resume.pdf` : downloadable resume
- `og-image.png` : link preview image for LinkedIn, WhatsApp, X
- `.nojekyll` : tells GitHub Pages to serve files as-is

## Run locally
No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy on GitHub Pages
1. Push this repo to GitHub (`0xKushwaha/portfolio`, public).
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch `main`, folder `/ (root)`, then **Save**.
5. Wait 1 to 2 minutes. The site appears at https://0xkushwaha.github.io/portfolio/.

Every push to `main` redeploys automatically.

## Customise
- **Resume:** replace `Ayush_resume.pdf`, keep the same file name.
- **Link preview:** after deploying, check it at https://www.opengraph.xyz.

## Shorter URL (optional)
Rename this repo to `0xKushwaha.github.io` to serve it at https://0xkushwaha.github.io,
then update the `og:url` and `og:image` lines in `index.html`.

## Custom domain (optional)
1. Add a `CNAME` file containing just your domain (e.g. `ayushkushwaha.dev`)
2. At your registrar, add A records for `@` to
   185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   and a CNAME for `www` to `0xkushwaha.github.io`
3. Settings > Pages: enter the domain, tick "Enforce HTTPS"
4. Update `og:url` and `og:image` in `index.html`
