# Conversion-Rate-Store.github.io

The organization's GitHub Pages site. It exists to hold the custom domain **`cdn-ab.conversionrate.store`**: every other Pages repository of the organization is served under it as a path.

| Repository | Served at |
| --- | --- |
| [ab-tests](https://github.com/Conversion-Rate-Store/ab-tests) | `https://cdn-ab.conversionrate.store/ab-tests/<client>/<test-name>/index.js` |
| [ab-media](https://github.com/Conversion-Rate-Store/ab-media) | `https://cdn-ab.conversionrate.store/ab-media/<client>/<test-name>/<file>` |

Older `https://conversion-rate-store.github.io/...` URLs redirect to the custom domain and keep working.

## Setup

- DNS: `cdn-ab.conversionrate.store` is a CNAME to `conversion-rate-store.github.io`.
- The domain is verified in the organization's Pages settings, so no other account can claim it.
- Settings → Pages: source **GitHub Actions**, custom domain `cdn-ab.conversionrate.store`, **Enforce HTTPS** on.

## Rules

- Do not add folders named like another Pages repository (`ab-tests`, `ab-media`): they would collide with its URLs.
- Changing or removing the custom domain changes the URL of every script and media file the A/B tool loads.
