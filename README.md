# Pinload website

The public pages for Pinload, served by GitHub Pages at <https://pinloaded.com>.

| Page | URL | Used for |
| --- | --- | --- |
| `index.html` | https://pinloaded.com/ | Home page / App Store marketing URL |
| `privacy.html` | https://pinloaded.com/privacy.html | App Store Privacy Policy URL, and the in-app link |
| `support.html` | https://pinloaded.com/support.html | App Store Support URL |

Plain HTML and one stylesheet (`assets/site.css`). No build step, no scripts,
no cookies, no analytics. `CNAME` holds the custom domain; `.nojekyll` makes
Pages serve the files as they are.

## Keeping the privacy policy true

The Coach section lists what the app sends to Anthropic. It must match
`SHARED` in `assets/js/ai.js` in the app's repo. When that list changes, bump
`CONSENT_VERSION` there, update this page, and change its effective date.

## Hosting

- Settings → Pages: deploy from branch `main`, folder `/ (root)`,
  custom domain `pinloaded.com`, Enforce HTTPS on.
- DNS at the registrar: four `A` and four `AAAA` records on the apex pointing at
  GitHub Pages, and `www` as a `CNAME` to `mpityo.github.io`.
- The domain is verified on the GitHub account, so no other account can
  point a Pages site at it.
