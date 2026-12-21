# SEOUL PICK — Multilingual Korea Travel & K-Beauty Select Shop

**Live site:** https://songjohnhawk.github.io/seoul-pick/

A mobile-first, single-page select shop for visitors to Korea, in five languages:
**English (EN) · 日本語 (JA) · 繁體中文 (ZH-TW) · Français (FR) · Deutsch (DE)**.

Editorial design (Juice-1 system): a white page with black ink, hairline rules and a bronze
accent (`#7b6856`); Libre Baskerville serif headings with Arimo sans body (Gelasio for Klook);
a full-bleed Seoul-dusk hero, a deep-teal feature banner, square-corner cards with fine-line
outline CTAs (`Book Now →` / `Buy Now →`), sliding black tab indicators and a horizontal
Activities carousel. Everything runs in one static `index.html` — no build step, no server,
no tracking scripts.

## What's inside

| Path | Description |
| --- | --- |
| `index.html` | Single-page app: CSS + JS inline, images from `assets/` (relative paths, ready for GitHub Pages). |
| `assets/` | Local images/photos — product photos (travel scenes, K-beauty & Amazon stills, eSIM art) plus 3 editorial shots for the hero, K-Beauty category card and Centellian24 banner. |

## Screens & behaviour

- **Home** — announcement strip (partner-link notice) · full-bleed Seoul-dusk hero with the
  5-language switch, brand lockup, hero CTA and section nav · serif mission statement ·
  **Category Navigation** (4 image cards → theme view) · **Editor's Picks TOP 4** ·
  **Travel & Stay** (All / Flights / Hotel tabs) · **Activities** carousel (Next button,
  arrow-key scroll) · **Centellian24** feature banner (opens that pick) · **K-Beauty Bestsellers**
  (Olive Young Global shipping note, copyable promo code `HANDLERONE86`, brand tabs) ·
  **Travel Essentials** (All / Saily·Airalo / Klook / Amazon tabs) · **Editorial Guide & FAQ**
  (static, crawlable) · **Shipping** facts · black footer (language, explore, guide, disclosure).
- **Sub-main (theme)** — black sticky topbar (back, brand, language row) · filter chips
  (All / K-Beauty / Tours & Pass / Flights & Stay / eSIM & Gear) · serif chapter heading ·
  product card grid (2 columns on mobile, 4 on desktop).
- **Product detail** — bottom sheet with photo, badge, why-we-picked-it, tips, and the
  outbound CTA. Deep links like `#kb-retinal` open the theme view with that product's sheet.
- **Language switch** — every label, product title, tip and CTA swaps instantly.
  Default language: 日本語.
- **Affiliate links** — live products open their real affiliate URL in a new tab
  (`target="_blank" rel="sponsored noopener noreferrer"`), localized per language where
  the partner supports it (Trip.com: `jp.` / `www.` / `tw.` / `fr.` / `de.`).
  Products still waiting on a partner link are marked `status: 'coming_soon'` and show a
  **準備中 (Coming Soon)** button that explains itself with a toast instead of a fake link.
- **No hard-coded prices** — offers are shown only as badges; prices and availability are
  confirmed on each official partner site.

## Affiliate partners

- **Trip.com** (flights & hotels) — partner tracking parameters are kept in every link.
- **Klook / Saily / Airalo** via Travelpayouts — short links (`klook.tpo.lu/…`,
  `saily.tpo.lu/…`, `tp.media/r?…`).
- **Olive Young Global** (K-Beauty 8 items — 4 bestsellers + 4 high-value picks: THOME The Glow Signature Set, medicube AGE-R Booster Pro 2nd Gen / Mini Plus, VT PDRN Essence 100 Double Set) — official affiliate short links
  `https://global.oliveyoung.com/if/rd?su=…` tied to reward code `HANDLERONE86`
  (30-day cookie), applied as `links.default` for all five languages.
- **Amazon** (6 items: `amz-gear` travel adapter, `amz-pack` packing cubes, plus high-value `amz-booster` medicube AGE-R Booster Pro, `amz-power` Anker 25,000mAh 165W Power Bank, `amz-pouch` Peak Design Tech Pouch, `amz-bose` Bose QuietComfort Headphones 2nd Gen) —
  US links `https://www.amazon.com/dp/<ASIN>?tag=maisonseoulbe-20` for en/zh-TW/fr/de,
  Japan links `https://www.amazon.co.jp/dp/<ASIN>?tag=maisonseouljp-22` for ja
  (linked store via OneLink; store ID `maisonseouljp-22`).

Affiliate disclosure is shown in the footer of every screen:
"本ページにはアフィリエイト広告が含まれます…" plus "Amazon のアソシエイトとして、当サイトは適格販売により収入を得ています。"
(and equivalents in EN / ZH-TW / FR / DE, incl. "As an Amazon Associate I earn from qualifying purchases.").

## CTA wording (per product kind)

Each product carries `kind: 'shop' | 'book'`. Live CTAs follow it in all five languages:

| kind | Products | ja | en | zh-TW | fr | de |
| --- | --- | --- | --- | --- | --- | --- |
| `shop` | K-Beauty, Amazon, eSIM | 今すぐ購入 → | Buy Now → | 立即購買 → | Acheter → | Jetzt kaufen → |
| `book` | Flights, hotels, Klook tours/passes, WOWPASS | 今すぐ予約 → | Book Now → | 立即預訂 → | Réserver → | Jetzt buchen → |

Every card CTA shows the wording plus a `→` arrow. `coming_soon` products keep the
**準備中 (Coming Soon)** button + toast.

## Accessibility & specs

- Mobile-first: the base layout is built for 390px (2-column card grid, stacked category cards,
  horizontal Activities carousel, full-width hero) and expands fluidly up to a 1440px desktop
  layout (4-column grids, 2×2 category cards, 32px side margin).
- Touch targets ≥44px for CTAs and card buttons, visible focus ring, `prefers-reduced-motion`
  support, arrow-key scrolling for horizontal regions, focus-trapped bottom sheet.
- Hash routes: `#home`, `#theme/kbeauty`, `#theme/tours`, `#theme/flights`, `#theme/esim`,
  `#theme/all`, and product anchors `#<product-id>` (e.g. `#kb-retinal`, `#kb-althea`,
  `#amz-gear`, `#amz-pack`, `#flight-icn`) which open the theme view with that product's sheet.

## Updating a product

All products live in the `PRODUCTS` array inside `index.html`:

```js
{id:'tour-busan', kind:'book', cat:'tours', img:'assets/busan-sky.jpg',
 badge:{ja:'…', en:'…', 'zh-TW':'…', fr:'…', de:'…'},
 site:'Klook', status:'live',
 links:{default:'https://klook.tpo.lu/…', ja:'…', en:'…', 'zh-TW':'…', fr:'…', de:'…'},
 title:{…}, reason:{…}}
```

- `kind: 'shop'` → Buy Now CTA; `kind: 'book'` → Book Now CTA.
- `status: 'live'` + `links` → CTA opens the affiliate URL in a new tab.
- `status: 'coming_soon'` (or no `links`) → CTA becomes "Coming Soon" + toast.
- `links[lang]` overrides `links.default` for that language.

## Search engines & AI answer engines (SEO / AEO / GEO)

Built so search engines (Google, Bing, Yahoo! JAPAN) and AI answer engines (ChatGPT, Claude,
Gemini, Perplexity) can read and cite the site without running JavaScript:

| File | Purpose |
| --- | --- |
| `robots.txt` | Explicit `Allow: /` for Googlebot, Google-Extended, Bingbot, Applebot, Yeti, Y!J-BRW, OAI-SearchBot, GPTBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User, PerplexityBot, GoogleOther + `Sitemap:` line |
| `sitemap.xml` | Homepage + `llms.txt`, `llms-full.txt`, `index.md` |
| `llms.txt` | Concise llms.txt v2.1 index: site purpose, collections, TOP 4, key facts, short FAQ, sources |
| `llms-full.txt` | Full catalog (23 picks, Japanese + English names & reasons, official partner links), 7 FAQs, editorial criteria |
| `index.md` | Clean Markdown version of the homepage (`<link rel="alternate" type="text/markdown">`) |
| `assets/og-cover.jpg`, `assets/logo.svg` | Open Graph / Twitter card image (1200×630) and Organization logo |

Inside `index.html`:

- **Head** — canonical, `hreflang="ja"` + `x-default`, description, Open Graph (5 locales), Twitter card,
  `rel="describedby"` → `llms.txt`, `rel="alternate" type="text/markdown"` → `index.md`.
- **JSON-LD** — `WebSite` + `Organization` (`@graph`), `ItemList` of all 23 `Product` items
  (name, image, description, category, brand where named, official partner link), `FAQPage` (7 Q&As).
  **No `offers` / `price` keys** — prices are never hard-coded (Amazon/affiliate policy).
- **Static Editorial Guide & FAQ** — visible section at the bottom of the home view (no JS needed):
  editorial criteria, full 23-item catalog with links, 7-question FAQ, sources. Localized in all
  5 languages via `data-i18n` keys (`guideTitle` … `guideSourceNote`) and re-rendered in JS with
  `renderGuide()`.
- **Language bar** — `translate="no"` + `class="notranslate"` on the container and each button so
  browser auto-translation never renames the language choices.

Note: this is a GitHub Pages *project* site (`/seoul-pick/`). Standard crawlers read `robots.txt`
only from the host root (`songjohnhawk.github.io/robots.txt`, controlled by GitHub), so the
`sitemap.xml` should be submitted manually in Google Search Console / Bing Webmaster Tools;
the `/seoul-pick/robots.txt` file still answers 200 for bots that look for per-path files.
Languages share one URL (JS switch), so only the default `ja` self-reference + `x-default` are
declared as `hreflang`.

When you change `PRODUCTS` or the guide copy, re-run the generator in the workspace
(`work/seoul-pick-aeo-geo/geo_build.py --apply`) so the static catalog, JSON-LD, `llms*.txt` and
`index.md` stay in sync.

© 2026 SEOUL PICK
