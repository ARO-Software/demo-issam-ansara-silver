# مجوهرات عصام عنصرة للفضة والساعات — Issam Ansara Silver & Watches

Demo website built by **ARO Solutions** for the web-agency outreach pipeline.

| | |
|---|---|
| **Business** | مجوهرات عصام عنصرة للفضة والساعات (Issam Ansara Silver & Watches) |
| **Category** | jewelry store |
| **pitch_type** | site |
| **Build date** | 2026-06-28 |
| **Demo URL** | https://aro-software.github.io/demo-issam-ansara-silver/ |

## About this build
A single-page, static demo site (no backend, no build step) for a since‑1970 specialist in
**fine sterling silver (925) and watches** in Amman.

- **Arabic-first, full RTL** (`<html lang="ar" dir="rtl">`), fluent MSA copy.
- Art direction: *"Atelier of Time & Silver"* — midnight slate + polished platinum/silver
  sheen + an oxblood dial-red accent. Cool and horological, distinct from gold jewellers.
- Typographic logotype generated from «عصام عنصرة» / "Issam Ansara" (no stretched images).
- Mobile-first (tested at 375px), ≥44px tap targets, fluid `clamp()` type, no horizontal scroll.
- Tasteful 60fps motion (transform/opacity only): hero staggered entrance, dial-ring reveal,
  IntersectionObserver scroll reveals, sticky condensing header, smooth-scroll, gentle gallery
  zoom. Fully `prefers-reduced-motion` safe.
- **Sections:** hero · نبذة (heritage, since 1970) · المجموعات (sterling 925, rings,
  bracelets + a watches line) · المعرض (gallery, real photos) · ساعات العمل والموقع
  (hours + Google Maps `<iframe>` + directions) · تواصل معنا (WhatsApp + tel CTAs).
- Credibility: 4.9★ from 80 reviews, est. 1970; «صُمّم بواسطة ARO Solutions»
  (https://www.aro.solutions) with Khalili Jewellery (https://khalilijewellery.com) as portfolio proof.
- No trackers, no consent banners, no localStorage-dependent core features.

## Contact wired
- **WhatsApp:** https://wa.me/962791432555 (with prefilled Arabic message)
- **Phone:** tel:+962791432555
- **Map:** Google Maps embed + directions link from `build_spec.json`.

## Hours
السبت–الخميس ١٠:٠٠ ص – ٩:٠٠ م · الجمعة مغلق
(today's row is highlighted and a live open/closed pill is computed in Amman time, UTC+3).

## Assets (`/assets/`)
Real photos from the business's Google Maps listing, cropped to isolate genuine product and
remove clutter:
- `storefront.jpg` — the real shopfront (heritage/about + gallery).
- `bracelets.jpg` — sterling-silver tennis bracelets (gallery feature / lead product).
- `watches.jpg` — two watches with the store's own "Issam Ansara · Since 1970" logo (watch line + gallery).

Originals `photo-1..5.jpg` are retained. `photo-2` (tacky "Welcome" shopping bags) and
`photo-5` (byte-identical duplicate of `photo-4`) are intentionally **not featured**.
No photos hotlinked or invented.

## Fonts
Loaded from Google Fonts (CDN; no consent-requiring trackers):
**Aref Ruqaa** (Arabic ceremonial display) · **Tajawal** (Arabic body) ·
**Cormorant Garamond** (Latin / numerals).

## Deploy (handled outside this step)
Repo `demo-issam-ansara-silver` under org **ARO-Software**; static files at root; GitHub Pages
on `main` (root). This build step does **not** run git/gh/deploy.

---
Demo by ARO Solutions
