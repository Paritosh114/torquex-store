# TorqueX — Performance-Tuned WooCommerce Store

> Premium motorcycle parts & components, built for every ride.

**TorqueX** is a retail e-commerce storefront I designed, built, and performance-tuned for a motorcycle-parts brand (delivered through TapCards LLC). It's a 1,000+ SKU **WooCommerce** catalog with a custom brand design system, a full SEO setup, and a serious performance overhaul.

🔗 **Live:** [torquexbike.com](https://torquexbike.com)

> This repository is a **case study** — it's a client store, so the source isn't published here. It documents the design, engineering, and results.

![TorqueX home](docs/home.jpg)
![Shop by category](docs/categories.jpg)

---

## What I delivered

- **Custom design system** — a cohesive brand kit (graphite + signal red) applied across product cards, buttons, price/badges, cart & checkout, pagination, and forms — implemented update-proof (no child-theme fork required).
- **Store fixes & merchandising** — resolved a critical issue where the shop page rendered zero products (WooCommerce page IDs pointed at deleted pages), rebuilt the category taxonomy, added a browsable mega-menu and a dedicated Brands page, and branded the single-product template.
- **Catalog data** — populated spec attributes across 140+ products from a supplier spreadsheet so every product shows a proper specification table; added a branded "image coming soon" placeholder and a "Coming Soon" state for not-yet-priced items.
- **Policies & checkout** — built Terms / Returns / Privacy / Shipping pages, wired GST-inclusive pricing, free-shipping thresholds, and T&C acceptance at checkout.

## Performance overhaul

- **Resolved a dual full-page-cache conflict** (two caching plugins fighting LiteSpeed) → cached homepage **654 ms → ~11 ms**.
- **WebP delivery for the entire media library** — converted heavy originals and added an `Accept`-aware `.htaccess` rewrite that serves `.webp` to supporting browsers. Example results: a 6.9 MB hero → **206 KB**, a 3.9 MB product image → **63 KB**; homepage payload **~41 MB → ~2–3 MB**.
- **Caching + minification** tuned conservatively to stay compatible with the page-builder/slider stack.

## SEO

Installed and configured **Rank Math** from scratch (there was no SEO plugin): meta + Open Graph, **Product schema (JSON-LD)**, breadcrumbs, and an XML sitemap — plus consistent NAP across the site and knowledge-graph data.

## Tech

**WordPress · WooCommerce · PHP · Elementor · LiteSpeed · Rank Math · ImageMagick (WebP)**

## My role

Designer & full-stack engineer — brand/design system, store engineering & data, SEO, and a measurable performance overhaul.

---

<sub>This case study is for portfolio purposes; product names and branding belong to their respective owners.</sub>
