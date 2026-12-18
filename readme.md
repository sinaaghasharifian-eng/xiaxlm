# XIAXLM — Stellar Token Website

Static, dependency-free website + Stellar asset manifest for the **XIAXLM** token.
Built to be dropped straight into **Cloudflare Pages** and served at **https://xiaxlm.pages.dev/**.

---

## ۱) خلاصه فارسی

این پکیج کامل و آماده‌ی آپلود است. هیچ مرحله‌ی build ندارد (نه npm، نه bundler): فقط فایل‌های استاتیک.
تصویر لوگو، فونت‌ها و افکت‌ها همه داخل `index.html` جاسازی شده‌اند تا سایت آفلاین هم کامل کار کند.

**فایل‌های موجود:**

| فایل | توضیح |
|---|---|
| `index.html` | کل سایت (HTML + CSS + JS در یک فایل). فونت Sora و لوگو به‌صورت base64 داخلش هستند. |
| `_headers` | هدرهای امنیتی + CORS برای `stellar.toml` + کش برای Cloudflare Pages |
| `_redirects` | ری‌رایت `/.well-known/stellar.toml` → `/stellar.toml` و چند مسیر کوتاه |
| `stellar.toml` | شناسنامه‌ی توکن (SEP-0001) — نسخه‌ی ریشه |
| `.well-known/stellar.toml` | همان فایل، در مسیر استانداردی که کیف‌پول‌ها می‌خوانند |
| `assets/logo.png` | لوگوی گرد، ۲۵۶×۲۵۶، **۵۷٬۰۶۲ بایت** (زیر ۶۰KB) |
| `assets/favicon.ico`, `apple-touch-icon.png`, `og-image.jpg` | آیکون‌ها و تصویر شبکه‌های اجتماعی |
| `assets/fonts/` | فایل خام فونت‌ها (Sora و Space Mono) — لایسنس SIL OFL |
| `404.html`, `robots.txt`, `sitemap.xml`, `site.webmanifest` | فایل‌های تکمیلی |
| `readme.md` | همین فایل |

**مشخصات توکن:**

| مورد | مقدار |
|---|---|
| Asset code | `XIAXLM` |
| Issuer (کارمند صادرکننده) | `GAVDGVXHQSIALY6G4KVTR6NREUXWF5NDNHGXWACEBAKI2VMHEVNRLXIA` |
| شبکه | Public Global Stellar Network ; September 2015 |
| دسیمال | ۷ |
| لینک معامله (دکمه‌ی اصلی سایت) | https://stellarterm.com/account/ |
| دامنه | https://xiaxlm.pages.dev/ |

**نکته‌ی مهم:** تعداد عرضه (supply) فعلاً `1,000,000,000` گذاشته شده است. اگر مقدار واقعی on-chain متفاوت است، در `index.html` داخل بلوک `const TOKEN = {...}` (فیلد `supply`) و در `stellar.toml` (فیلد `fixed_number`) عدد درست را بگذارید. کلید عمومی داده‌شده از نظر checksum معتبر است (CRC-16 بررسی شد).

---

## 2) What this is

A single-page site for an issued Stellar asset, plus the `stellar.toml` ("ID card") that wallets,
anchors and explorers read to display the token correctly.

**Highlights**

- **Animated crypto background** — canvas starfield, a **rotating 3D globe** with continent dot-map,
  orbiting satellite, live trade arcs with travelling pulses, plus a **fading overlay of moving
  numbers and cryptographic codes** (hex, `sha256:`, Stellar `G…` keys, ledger numbers, `tx.` hashes).
- **Glitch logo** — RGB-split clip-path glitch that bursts on load, on a timer, and on click.
- **Drop-down menus** — desktop hover + click menus with staggered items, and an accordion
  drop-down menu inside the mobile panel. Fully keyboard closable (`Esc`), `aria-expanded` wired.
- **Zoom transitions** — hero zoom-in on load, preloader zoom-out, scroll-linked zoom-in/zoom-out
  section reveals, zoom pulse when jumping to an anchor, card/step hover zoom.
- **Typography** — **Sora** (variable 100–800) for display and body, **Space Mono** for keys/codes.
  Both are **SIL Open Font License 1.1** → free for commercial use. Embedded as base64 so there is
  no external request, no FOUT and no font CDN dependency.
- **Zero dependencies, zero tracking** — no cookies, no analytics, no external scripts or CDNs.
  Runs from `file://`, works offline, satisfies a strict CSP.

## 3) File tree

```
xiaxlm/
├── _headers                    # Cloudflare Pages headers (security, CORS, caching)
├── _redirects                  # /.well-known/stellar.toml → /stellar.toml
├── 404.html                    # styled not-found page
├── index.html                  # the whole site (fonts + logo inlined)
├── readme.md                   # this file
├── robots.txt
├── site.webmanifest
├── sitemap.xml
├── stellar.toml                # Stellar asset manifest (SEP-0001)
├── .well-known/
│   └── stellar.toml            # same manifest at the canonical path
└── assets/
    ├── logo.png                # 256×256 circular PNG, 57,062 bytes (≈56 KB < 60 KB)
    ├── favicon.ico             # 16/32/48/64
    ├── apple-touch-icon.png    # 180×180
    ├── og-image.jpg            # 1200×630 social card
    └── fonts/
        ├── sora.woff2          # Sora variable, SIL OFL 1.1
        └── spacemono.woff2     # Space Mono 400, SIL OFL 1.1
```

## 4) Deploy to Cloudflare Pages

### Option A — GitHub (recommended, gives you CI on every push)

1. Create a repository and push the **contents of this folder** to the repo root
   (so `index.html` sits at the top level of the repo).
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git** → pick the repo.
3. Build settings:
   - **Framework preset:** `None`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/` (or leave it empty — the repo root *is* the site)
4. **Save and Deploy.** First deploy lands on `<project>.pages.dev`.
5. Project → **Custom domains** → the project name must be `xiaxlm` for the URL
   `https://xiaxlm.pages.dev/` to match. If the name is different, either rename the project
   (Settings → rename) or update the domain strings inside `stellar.toml`, `index.html`
   (`<link rel="canonical">`, OG tags, JSON-LD) and `sitemap.xml`.

### Option B — Direct upload (Wrangler, no Git)

```bash
npm i -D wrangler
npx wrangler pages deploy . --project-name=xiaxlm
```

### Option C — Drag & drop

Dashboard → Workers & Pages → Create → Pages → **Upload assets** → drag this folder → Deploy.

> `_headers` and `_redirects` must sit in the **output root** (next to `index.html`).
> Files starting with `_` and dot-folders like `.well-known/` are fine — Cloudflare serves them,
> just don't rename them.

## 5) After deploying — verification checklist

| Check | Expected |
|---|---|
| `https://xiaxlm.pages.dev/` | site loads, globe rotates, logo glitches |
| `https://xiaxlm.pages.dev/.well-known/stellar.toml` | plain-text TOML, `Access-Control-Allow-Origin: *` |
| `https://xiaxlm.pages.dev/assets/logo.png` | 256×256 circular PNG, ≤60 KB |
| `curl -I https://xiaxlm.pages.dev/assets/logo.png` | `cache-control: public, max-age=31536000, immutable` |
| `https://stellar.expert/explorer/public/asset/XIAXLM-GAVDGVXHQSIALY6G4KVTR6NREUXWF5NDNHGXWACEBAKI2VMHEVNRLXIA` | asset page resolves and shows the logo/description once indexed |
| [SEP-1 validator](https://stellar-expert.github.io/stellar-toml-validator/) | passes |

The manifest **must** live at `/.well-known/stellar.toml` with open CORS — that is the only path
wallets look at. This package ships the real file there *and* a `_redirects` fallback to
`/stellar.toml`, so both URLs work.

## 6) Editing content

Everything is in `index.html`:

- **Token values** — top of the last `<script>` block:

  ```js
  const TOKEN = {
    code: 'XIAXLM',
    issuer: 'GAVDGVXHQSIALY6G4KVTR6NREUXWF5NDNHGXWACEBAKI2VMHEVNRLXIA',
    domain: 'xiaxlm.pages.dev',
    decimals: 7,
    supply: 1000000000,          // ← real on-chain total supply
    tradeUrl: 'https://stellarterm.com/account/'
  };
  ```

  The animated counter reads `data-count` on the supply stat — keep the two in sync.

- **Trade button** — the CTA buttons are plain links; search for `stellarterm.com/account/`
  and replace all of them if the venue changes.
- **Logo** — swap `assets/logo.png` (keep it 256×256 and under 60 KB) **and** re-embed the base64
  copy inside `index.html` (`--logo: url("data:image/png;base64,…")`), otherwise the in-page
  glitch layers keep the old art. `assets/og-image.jpg` is separate.
- **Emails / org details** — `stellar.toml` (`ORG_OFFICIAL_EMAIL`, `ORG_SUPPORT_EMAIL`) and the
  same strings in the footer if you want them public.
- **Colors** — CSS custom properties at the top of `<style>` (`--cyan`, `--teal`, `--violet`, `--bg`).

## 7) Design / effect inventory

| Requirement | Where it lives |
|---|---|
| Animated cryptocurrency background | `#bg-space` (starfield + globe), `#bg-stream` (code rain), `.bg-aurora`, `.bg-grid`, `.scanlines` |
| Rotating globe | `startCanvas()` → Fibonacci sphere, spherical-harmonic land mask, yaw rotation, depth-sorted dots, graticule, trade arcs |
| Fading overlay of numbers & crypto codes | `#bg-stream` canvas + radial CSS mask (`mask-image`) so it fades at the edges |
| Glitch logo | `.logo-glitch::before/::after` + `@keyframes glitchA/B`, burst scheduler in JS |
| Drop-down menus | `nav.primary .nav-item` (desktop), `#mnav .m-group` (mobile accordion) |
| Zoom in / out transitions | `@keyframes heroZoom`, `#loader.done`, `[data-reveal]` scale states, `.zoom-pulse`, hover `scale()` on cards/steps |
| High-quality creative font | Sora + Space Mono, both SIL OFL, embedded |
| Single CTA to the trading page | `https://stellarterm.com/account/` on every `.btn-primary` |

Accessibility & performance: `prefers-reduced-motion` disables all animation and the canvases stay
static; DPR capped at 2; rendering pauses when the tab is hidden; every interactive element is
keyboard reachable with visible focus rings.

## 8) License & disclaimers

- **Code in this package:** yours to use, modify and deploy for the XIAXLM project.
- **Fonts:** Sora and Space Mono are licensed under the **SIL Open Font License 1.1** — free for
  commercial use, embedding and redistribution. Keep the license notice if you redistribute the
  font files themselves.
- **Logo:** generated for this project; check that it does not resemble a third-party mark
  (including the Stellar Development Foundation logo) before commercial use.
- Nothing on the site is investment advice. Digital assets are volatile and can lose all value.
  Never ask users for secret keys; the site is static and non-custodial by design.

---

**Token:** `XIAXLM` · **Issuer:** `GAVDGVXHQSIALY6G4KVTR6NREUXWF5NDNHGXWACEBAKI2VMHEVNRLXIA` · **Trade:** https://stellarterm.com/account/
