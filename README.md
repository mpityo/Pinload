# Pinload website

The public pages for Pinload, served by GitHub Pages at <https://pinloaded.com>.

| Page | URL | Used for |
| --- | --- | --- |
| `index.html` | https://pinloaded.com/ | Home page / App Store marketing URL |
| `privacy.html` | https://pinloaded.com/privacy.html | App Store Privacy Policy URL (the app needs an in-app link to it too, guideline 5.1.1(i)) |
| `support.html` | https://pinloaded.com/support.html | App Store Support URL |
| `programs/v1.json` | https://pinloaded.com/programs/v1.json | The workout programs the app downloads between app updates. Built by `node tools/build-catalog.mjs` in the app's repo; copy it here, never edit it by hand (app repo `docs/program-updates.md`) |

Plain HTML and one stylesheet (`assets/site.css`). No build step, no scripts,
no cookies, no analytics. `CNAME` holds the custom domain; `.nojekyll` makes
Pages serve the files as they are.

## Keeping the privacy policy true

The Coach section lists what the app sends to Anthropic. It must match
`SHARED` in `assets/js/ai.js` in the app's repo. When that list changes, bump
`CONSENT_VERSION` there, update this page, and change its effective date.
The app repo's `test/consent.test.mjs` checks its copy at
`public-site/privacy.html`, so copy this page there too whenever it changes.

## Hosting

1. Verify `pinloaded.com` on the GitHub account first (profile Settings →
   Pages → Add a domain), so no other account can point a Pages site at it.
2. DNS at the registrar: four `A` and four `AAAA` records on the apex
   pointing at GitHub Pages, and `www` as a `CNAME` to `mpityo.github.io`.
3. Repo Settings → Pages: deploy from branch `main`, folder `/ (root)`,
   custom domain `pinloaded.com`.
4. Once GitHub has issued the certificate (can take up to a day after DNS
   resolves), tick Enforce HTTPS.
5. Email: GitHub Pages doesn't handle mail. Set up forwarding (or MX and SPF
   records) for `support@pinloaded.com` at the registrar, and test it before
   submitting to the App Store.
