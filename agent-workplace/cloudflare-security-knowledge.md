# Portfolio Site (`akaash.dev`) — Security & Cloudflare Knowledge Base

- **Domain:** `akaash.dev`
- **Cloudflare Zone ID:** `e69fafc0b09269c127ba989251e1a460`
- **Plan:** Free Website
- **Origin Hosting:** GitHub Pages (`akaashdev/portfolio-site`, `CNAME` -> `akaash.dev`)

---

## 1. Baseline Audit Findings (2026-12-19)

### Traffic Snapshot (7-day window: 2026-12-12 to 2026-12-19 UTC)
- **Total requests:** 423 (`200`: 296, `304`: 15, `301`: 3, `204`: 3, `4xx`: 106 / 25.1%)
- **Top scanner sources:**
  - `167.71.175.236` (US, `l9scan/2.0` / LeakIX)
  - `206.81.24.227` (DE, `l9scan/2.0` / LeakIX)
  - `45.148.10.16` (NL, WordPress plugin scanner)
  - `103.253.27.215` (SG, WordPress/XML-RPC scanner)
  - `45.148.10.123` (NL, `.env` / `config.json` / `.git/config` / `actuator` scanner)
- **Status:** All probes returned `404` or `405` (no `200` leaks).

### Cloudflare Configuration Gaps Found
- `always_use_https`: `"off"` -> should be `"on"`
- `min_tls_version`: `"1.0"` -> should be `"1.2"`
- `ssl`: `"full"` -> should be `"strict"` (Full (Strict))
- `security_header` (HSTS): disabled -> should be enabled
- No custom WAF rules (`http_request_firewall_custom`) or response header transform rules (`http_response_headers_transform`)
- `DNSSEC`: Pending automatic DS record publication (Cloudflare Registrar)

---

## 2. Cloudflare Dashboard Hardening Checklist

### A. SSL/TLS
1. **SSL/TLS -> Overview:** Set encryption mode to **Full (strict)**.
2. **SSL/TLS -> Edge Certificates:**
   - **Always Use HTTPS:** On
   - **Automatic HTTPS Rewrites:** On
   - **Minimum TLS Version:** TLS 1.2
   - **TLS 1.3:** On
   - **HTTP Strict Transport Security (HSTS):** Enable (start with `Max Age` = 1 month, `No-Sniff` = On; increase to 6–12 months once verified).

### B. DNS
1. **DNS -> Settings:** Leave **DNSSEC** as-is while `pending` (Cloudflare automatically publishes the DS record for Cloudflare-managed domains).

### C. WAF — Allowlist Custom Rule (Recommended over Blocklist)
**Navigate to:** `Security -> Security rules -> Create rule -> Custom rules`
- **Rule name:** `Allowlist static routes only`
- **Action:** `Block`
- **Expression (Edit expression):**
```text
not (
  http.request.method in {"GET" "HEAD"} and (
    http.request.uri.path in {
      "/"
      "/index.html"
      "/app-ads.txt"
      "/favicon.ico"
      "/robots.txt"
      "/sitemap.xml"
      "/amateurdeveloper/privacy-policy.html"
      "/amateurdeveloper/terms-and-conditions.html"
    } or
    starts_with(http.request.uri.path, "/assets/") or
    starts_with(http.request.uri.path, "/css/") or
    starts_with(http.request.uri.path, "/img/") or
    starts_with(http.request.uri.path, "/js/") or
    starts_with(http.request.uri.path, "/.well-known/") or
    starts_with(http.request.uri.path, "/cdn-cgi/")
  )
)
```
> **Note:** Whenever you add a new top-level page or directory to the site, add it to this rule before deploying.

### D. Rate Limiting & Bots
1. **Security -> Security rules -> Create rule -> Rate limiting rules:**
   - **If incoming requests match:** Hostname equals `akaash.dev` (or all incoming requests)
   - **When rate exceeds:** `150` requests per `10 seconds` (counted by IP — a cold page load fetches ~47 assets)
   - **Then take action:** `Block` for `10 seconds`
2. **Security -> Bots:** Enable **Bot Fight Mode**.
3. **Security -> Settings:** Set **Security Level** to `Medium` (or `High` during attacks) and keep **Browser Integrity Check** `On`.

### E. Security Response Headers (Transform Rules)
**Navigate to:** `Rules -> Overview -> Create rule -> Response Header Transform Rule` (or `Rules -> Templates`)
- **When incoming requests match:** All incoming requests
- **Set static headers:**
  - `X-Content-Type-Options`: `nosniff`
  - `X-Frame-Options`: `DENY`
  - `Referrer-Policy`: `strict-origin-when-cross-origin`
  - `Permissions-Policy`: `camera=(), microphone=(), geolocation=()`
  - `Content-Security-Policy-Report-Only` (test first, then rename to `Content-Security-Policy`):
    ```text
    default-src 'self'; script-src 'self' https://ajax.googleapis.com https://www.googletagmanager.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https://www.google-analytics.com https://www.googletagmanager.com; connect-src 'self' https://www.google-analytics.com https://analytics.google.com https://stats.g.doubleclick.net; font-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'
    ```

---

## 3. Repository Hardening Applied (2026-12-19)
- Updated `.gitignore` to ignore `agent-workplace/`, `.cloudflare_token`, `.DS_Store`, and `.env*`.
- Moved `.cloudflare_token` into `agent-workplace/.cloudflare_token`.
- Upgraded jQuery in `index.html` from `1.11.0` to `3.7.1` with Subresource Integrity (`sha384-1H217gwSVyLSIfaLxHbE7dRb3v4mYCKbpQvzx0cegeju1MVsGrX5xXxAvs/HgeFs`, `crossorigin="anonymous"`).
- Updated `js/main.js` and `js/script.js` from deprecated `$(window).load(...)` and unquoted `a[href*=#]` selectors to jQuery 3.x compatible `$(window).on('load', ...)` and `a[href*="#"]`.
- Extracted inline `<script>` blocks from `index.html` into `js/gtag-init.js` and `js/script.js` to support a strict CSP without `'unsafe-inline'` for scripts.
