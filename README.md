# FiftyPiFS homepage

The homepage for FiftyPiFS (Fifty Penguins In Fuzzy Socks): a home for Patrick's curiosity projects and future business ideas.

Static HTML with no build step: the homepage (`index.html`) and the Cadence suite page (`cadence/index.html`). Open it in a browser to preview.

## Hosting

Served by GitHub Pages from the root of `main` at **https://fiftypifs.dev** (set by the `CNAME` file).
Pushing to `main` redeploys the site.

DNS for `fiftypifs.dev`:

| Type  | Name  | Value |
|-------|-------|-------|
| A     | `@`   | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| AAAA  | `@`   | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| CNAME | `www` | `fiftypifs.github.io` |

`.dev` domains are HTTPS-only, so the site won't load until GitHub has issued the certificate.
After that, turn on **Enforce HTTPS** in Settings → Pages.
