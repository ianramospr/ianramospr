# Ian Ramos

I build thoughtful digital experiences and independent products.

[Website](https://ianramospr.com) · [GitHub](https://github.com/ianramospr)

## Sites in this repo

Plain static files, no build step. Each folder is its own Cloudflare Pages project,
connected to `main`, with an empty build command:

| Folder | Pages project | Output directory | Domain |
| --- | --- | --- | --- |
| `portfolio/` | `ianramospr` | `portfolio` | ianramospr.com |
| `apps/chao/public/` | `chao-ianramospr` | `apps/chao/public` | chao.ianramospr.com |
| `apps/bartender/public/` | `bartender-ianramospr` | `apps/bartender/public` | bartender.ianramospr.com |

Each folder has its own `_headers` (security headers) and `404.html`. Chao's
`_redirects` sends `/download` to the App Store.

Run `npm test` (Node 22+) before pushing. It checks links, page weight, headers
and the legal pages.

To add an app: create `apps/<slug>/public/`, add it to `sites` in
`tests/websites.test.mjs`, and create a new Pages project with that output folder.

Bartender photos go in `apps/bartender/public/assets/fotos/` as `.webp` (4:5), videos in
`assets/videos/` as `.mp4` under 25 MB (the Cloudflare Pages per-file limit). Swap each
`pendiente.svg` placeholder in `index.html` for the real file.

```html
<video controls preload="metadata" playsinline poster="/assets/videos/mojito.webp" src="/assets/videos/mojito.mp4"></video>
<a class="button" href="/assets/certificado.pdf">Descargar certificado (PDF)</a>
```
