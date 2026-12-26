![TorqueX — Performance-Tuned WooCommerce Store](docs/cover.jpg)

# TorqueX — Performance-Tuned WooCommerce Store

> Premium motorcycle parts & components, built for every ride.

A retail **WooCommerce** storefront with 149 published products (more on the way), styled, repaired and performance-tuned for a motorcycle-parts brand through TapCards LLC: a custom brand design system, full SEO, and a serious speed overhaul.

![live](https://img.shields.io/badge/status-live-brightgreen?style=flat-square) ![stack](https://img.shields.io/badge/stack-WordPress·WooCommerce·PHP-21759B?style=flat-square)

**Live:** [torquexbike.com](https://torquexbike.com)

![TorqueX product page: D.I.D chain with price, stock and add to cart](docs/home.jpg)

> Case study — it's a client store, so the source isn't published here.

## Performance overhaul — before → after

Image sizes before and after, measured on the live site.

| Metric | Before | After |
| --- | --- | --- |
| Homepage image payload | **~41 MB** | **~2–3 MB** |
| Hero image | **6.9 MB** | **206 KB** |
| A product image | **3.9 MB** | **63 KB** |
| A 2.7 MB PNG → WebP | 2.7 MB | **180 KB (−93%)** |

**How:** (1) found **a second full-page cache fighting LiteSpeed** and made LiteSpeed the sole cache; (2) the media library had WebP siblings that were *never being served* — I converted the heavy originals and added an `Accept`-aware `.htaccess` rewrite that serves `.webp` to supporting browsers site-wide, with `Vary: Accept`. Still open: the first uncached response is still ~4.4 s due to the page-builder/Woo PHP stack — mitigated by full-page cache; deeper gains need plugin trimming.

## What else I delivered

- **Custom design system** — a cohesive brand kit (graphite + signal red) across product cards, buttons, price/badges, cart & checkout, pagination and forms — update-proof (no child-theme fork).
- **Critical store fix** — the shop page rendered **zero products** because WooCommerce's page IDs pointed at deleted pages; repointed them, removed 45 empty and duplicate categories, added a browsable mega-menu + a Brands page, and branded the single-product template.
- **Catalog data** — populated spec attributes across 140+ products from the client's spreadsheet so each has a real spec table; added a branded placeholder + a "Coming Soon" state for not-yet-priced items.
- **SEO from zero** — installed & configured Rank Math (there was none): meta + Open Graph, **Product JSON-LD**, breadcrumbs, XML sitemap, consistent NAP.

![TorqueX: brands page](docs/categories.jpg)

## Tech

**WordPress · WooCommerce · PHP · Elementor · LiteSpeed · Rank Math · ImageMagick (WebP) · .htaccess**

## My role

Founder of TapCards LLC. I led the project end to end: brand and design system, store engineering & data, SEO, and a measurable performance overhaul.

---

<sub>Styled, engineered and optimised by me. Client project; the brand belongs to its owner.</sub>
