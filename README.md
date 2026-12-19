# SEOUL PICK — Multilingual Korea Travel & K-Beauty Select Shop

**Live site:** https://songjohnhawk.github.io/seoul-pick/

A mobile-first, single-page select shop for visitors to Korea, in five languages:
**English (EN) · 日本語 (JA) · 繁體中文 (ZH-TW) · Français (FR) · Deutsch (DE)**.

Inspired by an in-flight duty-free catalogue: a glass masthead, a pastel quick-category
story bar, theme collections, and a "Duty-Free Selection" of picks. Everything runs in one
static `index.html` — no build step, no server, no tracking scripts.

## What's inside

| Path | Description |
| --- | --- |
| `index.html` | Single-page app: CSS + JS inline, images from `assets/` (relative paths, ready for GitHub Pages). |
| `assets/` | 15 local images/photos (travel scenes, K-beauty stills, eSIM illustration). |

## Screens & behaviour

- **Home** — glass masthead with 5-language switch · quick category story bar · hero cover ·
  Editor's Note · **THE COLLECTION** theme mosaic (Working Holiday, Ski & Tour, K-Beauty,
  Flights & Stay) · **DUTY-FREE SELECTION TOP 4** · footer with affiliate disclosure.
- **Sub-main (theme)** — sticky filter chips (All / K-Beauty / Tours & Pass / Flights & Stay /
  eSIM & Gear) · chapter banner · product cards with pastel category strips.
- **Product detail** — bottom sheet with photo, badge, why-we-picked-it, three tips, and the
  outbound CTA.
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
- **Olive Young Global** (K-Beauty 4 items) — official affiliate short links
  `https://global.oliveyoung.com/if/rd?su=…` tied to reward code `HANDLERONE86`
  (30-day cookie), applied as `links.default` for all five languages.
- **Amazon** (2 travel-gear items: `amz-gear` travel adapter, `amz-pack` packing cubes) —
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

Home TOP 4 buttons use the same wording without the arrow. `coming_soon` products keep the
**準備中 (Coming Soon)** button + toast.

## Accessibility & specs

- Reference width 390px; fluid from 320–430px; on ≥720px the page sits in a centered
  430px mobile frame.
- Body text 16px, touch targets ≥44px, 3px focus ring, `prefers-reduced-motion` support,
  arrow-key scrolling for horizontal regions, focus-trapped bottom sheet.
- Hash routes for testing: `#home`, `#theme/kbeauty`, `#theme/tours`, `#theme/flights`,
  `#theme/esim`, `#theme/all`.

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

© 2026 SEOUL PICK
