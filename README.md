# FinRS

Website for FinRS, short for Finishers: software for financial companies, built all the way to done.

The whole site is `index.html` (styles, scripts and animations inline; fonts from Google Fonts). Open it in a browser to view it locally.

## Files

| File | What it's for |
|---|---|
| `index.html` | The site |
| `favicon.svg` | Browser tab icon (vector, modern browsers) |
| `favicon.ico` | Browser tab icon fallback (16, 32, 48, 256 px) |
| `apple-touch-icon.png` | Icon when saved to an iPhone or iPad home screen |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Android and installed-app icons |
| `site.webmanifest` | App name, colours and icons for "Add to home screen" |
| `og-image.png` | Preview image shown when the link is shared on WhatsApp, LinkedIn, Slack, X and so on |

## Publishing

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.

The share-preview tags in `index.html` point at `https://ramya-dotcom.github.io/fin-rs/`. If the site moves to its own domain, update the `canonical`, `og:url`, `og:image` and `twitter:image` lines to match.

Before launch, replace `hello@yourdomain.com` in `index.html` with the real contact address.
