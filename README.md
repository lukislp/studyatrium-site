# studyatrium-site

The marketing website for [StudyAtrium](https://github.com/lukislp/studyatrium) at
<https://studyatrium.com>: plain static HTML and CSS, German at `/`, English at `/en/`. No build
step, no JavaScript, no external requests (no web fonts from a CDN, no analytics, no cookies), so
the site needs no cookie banner and sends visitor data to no third party.

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | German page (default) |
| `en/index.html` | English page |
| `404.html` | Not-found page, served by Cloudflare Pages for unknown paths |
| `assets/css/site.css` | The one stylesheet; colours are the app's tokens from `lukislp/studyatrium` `css/base.css`, light and dark via `prefers-color-scheme` |
| `assets/fonts/` | DM Sans and DM Mono as woff2 (SIL Open Font License 1.1, `OFL.txt`), copied from `lukislp/studyatrium` |
| `assets/img/` | App icon, favicon, Open Graph image, stills from the promo video (Live Activity, widgets, Watch) |
| `assets/img/shots/{de,en}/{iphone,ipad}/` | The App Store screenshots (demo data, dark theme), one set per language |
| `assets/img/badges/` | Apple's official "Download on the App Store" badges (black and white, `de-de` and `en-us`), unmodified, from Apple Marketing Tools; Apple's artwork, see `LICENSE.txt` there |
| `assets/video/` | The promo video, its poster and the WebVTT tracks (German subtitles for the English on-screen text, English captions) |
| `_headers` | Security and cache headers for Cloudflare Pages (strict CSP, HSTS, Referrer-Policy, Permissions-Policy) |
| `robots.txt`, `sitemap.xml` | Crawling; both pages carry canonical and `hreflang` links |

Every claim on the pages comes from one of the StudyAtrium repositories or from the legal pages on
legal.lktec.org. When a feature changes there, change it here too; do not add numbers, ratings or
quotes that no repository backs.

## Preview locally

Any static file server works. With Python:

```text
python -m http.server 8080
```

then open <http://localhost:8080/> and <http://localhost:8080/en/>. The two pages also work when
opened directly from disk (relative paths); `404.html` uses root paths and needs the server.

`_headers` is only applied by Cloudflare Pages. To check the CSP locally, use
`npx wrangler pages dev .` instead, which applies it.

## Deploy

Cloudflare Pages builds nothing: the repository root is the output directory. Every push to `main`
deploys production; pull requests get a preview URL on `*.pages.dev` (kept out of search engines by
`_headers`). The one-time setup (Pages project, domains, redirects) is in [DEPLOY.md](DEPLOY.md).

## Checks before merging

- Both pages: one `h1`, landmarks (`header`, `nav`, `main`, `footer`), skip link, `lang` on `html`
  and on every link to the other language.
- Contrast: body text, muted text and accent text are at least 4.5:1 in both themes (values are
  noted next to each token in `site.css`).
- No request leaves the origin: in the browser's network panel, every request goes to the site
  itself.
- Every page links the Impressum (legal notice), privacy policy, terms of use and accessibility
  statement in the footer.

## Licences

- HTML, CSS and documentation: GNU Affero General Public License v3.0 ([LICENSE](LICENSE)), like
  the server. The exceptions below keep their own terms.
- Fonts: SIL Open Font License 1.1 (`assets/fonts/OFL.txt`).
- App Store badges: Apple Inc., used unmodified under Apple's App Store Marketing Guidelines
  (`assets/img/badges/LICENSE.txt`).
- Music in the promo video: "Happy Beats & Business Moves Vol. 12" by Sascha Ende, CC BY 4.0
  (credited in the page footer).
- The name, icon and App Store listing are not covered by a code licence; see `TRADEMARKS.md` in
  `lukislp/studyatrium`.
