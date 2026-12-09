# Deploying studyatrium.com

One-time setup in the Cloudflare dashboard. Every step is a click path; nothing needs a terminal.
Both zones (`studyatrium.com` and `studyatrium.app`) are assumed to be on Cloudflare already.

## 1. Pages project

1. **Workers & Pages → Create → Pages → Connect to Git.**
2. Pick the repository `lukislp/studyatrium-site`.
3. Settings:
   - Project name: `studyatrium-site` (if you choose another name, change the two `pages.dev`
     lines at the end of `_headers`).
   - Production branch: `main`.
   - Framework preset: **None**.
   - Build command: leave empty.
   - Build output directory: `/` (the repository root).
4. **Save and Deploy.** The first deployment appears at `https://studyatrium-site.pages.dev`.

Pull requests then get preview deployments automatically; `_headers` marks every `pages.dev`
address `noindex`.

## 2. Custom domains on studyatrium.com

In the Pages project: **Custom domains → Set up a custom domain**.

1. Add `studyatrium.com`. Cloudflare creates the DNS record and the certificate.
2. Add `www.studyatrium.com` the same way. This gives `www` a proxied DNS record and a certificate;
   the redirect in step 3 then sends it to the apex.

## 3. Redirect www.studyatrium.com to studyatrium.com

Zone `studyatrium.com` → **Rules → Redirect Rules → Create rule**:

- Name: `www to apex`
- When incoming requests match: **Custom filter expression**, field *Hostname*, operator *equals*,
  value `www.studyatrium.com`.
- Then: **Dynamic** redirect, expression
  `concat("https://studyatrium.com", http.request.uri.path)`, status **301**, **Preserve query
  string** on.

Also under **SSL/TLS → Edge Certificates**: **Always Use HTTPS** on.

## 4. Redirect studyatrium.app to studyatrium.com (push. and voice. untouched)

`push.studyatrium.app` (push relay) and `voice.studyatrium.app` (Alexa voice bridge) must keep
working exactly as they are. The rule below matches the two exact host names only, so every other
subdomain is never matched.

1. Zone `studyatrium.app` → **DNS → Records.** If `studyatrium.app` (shown as `@`) and
   `www.studyatrium.app` have no record yet, add for each: type **AAAA**, content `100::`,
   **Proxied** (orange cloud). This is Cloudflare's placeholder address for hosts that only exist to
   be redirected. Do not edit or delete the `push` and `voice` records or any Worker route.
2. **Rules → Redirect Rules → Create rule**:
   - Name: `studyatrium.app to studyatrium.com`
   - When incoming requests match: **Custom filter expression**, *Hostname* *equals*
     `studyatrium.app`, **Or**, *Hostname* *equals* `www.studyatrium.app`.
   - Then: **Dynamic** redirect, expression
     `concat("https://studyatrium.com", http.request.uri.path)`, status **301**, **Preserve query
     string** on.
3. Do not use a Bulk Redirect with "Include subdomains", and do not use a wildcard host in the
   rule: either would catch `push.` and `voice.` too.

## 5. Check

In a browser (a private window avoids cached redirects):

- `https://studyatrium.com/` shows the German page, `https://studyatrium.com/en/` the English page.
- `https://www.studyatrium.com/en/`, `https://studyatrium.app/` and `https://www.studyatrium.app/`
  each end on `https://studyatrium.com/...`.
- `https://studyatrium.com/does-not-exist` shows the 404 page.
- Developer tools → **Network**: every request goes to `studyatrium.com`; the response headers of
  the page include `content-security-policy` and `strict-transport-security`.
- Developer tools → **Console**: no CSP violations.
- The response of `https://studyatrium.com/` has no `set-cookie` header, and in the Pages project
  **Metrics → Web Analytics** stays off. The privacy policy (section 13.2 on legal.lktec.org) says
  the site sets no cookies and Cloudflare runs no analytics for it; leave Web Analytics, Logpush and
  Bot Fight Mode off, or update the policy first.
- The push relay and the Alexa skill still work (a test notification from your server, one Alexa
  question).

## Notes

- `Strict-Transport-Security` in `_headers` carries `includeSubDomains`, which applies to
  `studyatrium.com` and all its subdomains (not to `studyatrium.app`). Every subdomain of
  `studyatrium.com` must therefore serve HTTPS. `preload` is deliberately not set; add it only once
  that is certain, as removal from the browser preload lists takes months.
- Cloudflare Pages allows files up to 25 MiB; the promo video is about 16 MB.
- The site sets no cookies and makes no third-party requests. Cloudflare as the host still processes
  visitors' IP addresses; the privacy policy names the site and its hosting in section 13.2
  (version 1.16, lukislp/legal#45). Merge that before connecting the domain.
