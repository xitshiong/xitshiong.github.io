# xitshiong.github.io

Charles Kok’s portfolio: **https://xitshiong.github.io/**.

This repository contains the production static build, not the development source.
The React/TypeScript source stays in [foldfolio-portfolio](https://github.com/xitshiong/foldfolio-portfolio).

GitHub Pages serves the root of `main` over HTTPS. `.nojekyll` disables Jekyll so
the built JavaScript, CSS, images and self-hosted fonts are served unchanged.

Project and legacy section URLs have static entry files so opening or reloading
them works without a server-side SPA rewrite. `404.html` keeps the portfolio's
own not-found page available for unknown URLs.

To publish an update, run `npm ci`, `npm run check` and `npm run build` in the
source repository and replace the static bundle here with the complete `dist/`
output; the build generates project/section entries and notices automatically.
Keep `.nojekyll`, `404.html`, the direct-route entries, and third-party notices.
Merging into `main` publishes
the update through GitHub Pages.

Third-party attribution is in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)
and the font license files under `fonts/`.
