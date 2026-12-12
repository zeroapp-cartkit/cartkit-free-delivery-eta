# Free Shopify OS 2.0 Dispatch Cutoff & Delivery ETA Section (`~1.8 KB`, MIT, Zero Apps)

A drop-in, zero-dependency Shopify Online Store 2.0 `.liquid` section for **Dawn (v16+)**, **Horizon (v4.5+)**, and any OS 2.0 theme.

- **Zero third-party scripts or monthly app fees** (replaces $9–$19/mo ETA badge apps)
- **Skips weekends automatically** when calculating dispatch & delivery windows (`addBizDays`)
- **Live countdown** to your Theme Editor cutoff hour (e.g., 3:00 PM)
- **Zero layout shift / Theme Editor controls** for colors, fallback copy, and business-day range

---

## 3-Step Install (2 Minutes)

1. In Shopify Admin, go to **Online Store → Themes → (`...`) Duplicate** your live theme first.
2. Open **Edit code → `sections/` → Add a new section** named `cartkit-free-delivery-eta.liquid` and paste [`sections/cartkit-free-delivery-eta.liquid`](./sections/cartkit-free-delivery-eta.liquid).
3. Open **Customize → Product page → Add section → `Free Delivery ETA`** and drag it above or below your Add to Cart button.

Or preview it live and copy/download in one click: **https://zeroappcartkit.com/free-snippet/**

---

## Why Replace Script-Heavy Cart & CRO Apps with Native Liquid?

Most Shopify Dawn/Horizon storefronts accumulate 3–5 separate CRO apps (**UpCart**, **Kaching Bundles**, **Vitals**, sticky ATC bars, delivery ETA badges) that inject **120–600 KB of external JavaScript** on initial paint and cost **$90–$250/mo**.

Building those components natively in Shopify OS 2.0 solves two common engineering problems:
1. **Eliminating `/cart/add.js` & `/cart/update.js` race conditions** by serializing cart mutations through a single FIFO promise queue (preventing dropped items when shoppers rapidly toggle upsells + shipping protection).
2. **Eliminating mobile scroll jank** by driving sticky mobile Add-to-Cart visibility with `IntersectionObserver` instead of `scroll` listeners.

---

## Full 7-Section Native Conversion Stack (`4.43 KB` Gzipped)

Need the full native replacement for **slide-out cart drawers, tiered volume bundles, and sticky mobile ATC** with zero recurring subscriptions?

**[ZeroApp CartKit OS 2.0](https://zeroappcartkit.com)** packages all 7 OS 2.0 `.liquid` sections + shared vanilla JS/CSS core (`14.54 KB` raw / `4.43 KB` gzipped):

1. **Pro Slide-Out Cart Drawer** (multi-tier free-shipping/gift progress bar, 1-click upsells, shipping protection toggle, serialized `/cart.js` queue)
2. **Tiered Volume & Bundle Cards** (`Buy 1 / Buy 2 Save 15% / Buy 3 Save 25%`)
3. **Bundle-Aware Sticky Mobile ATC** (`IntersectionObserver`)
4. **Dynamic Dispatch Cutoff & Delivery ETA**
5. **Us vs. Them Comparison Matrix**
6. **Inline-SVG Trust Strip**
7. **Review / Urgency Proof Strip**

- **Live interactive Dawn/Horizon demo:** https://zeroappcartkit.com/demo/
- **UpCart / Kaching / Rebuy cost & weight comparison:** https://zeroappcartkit.com/compare/
- **Single-Store License:** `$129` once (14-day defect refund guarantee, zero recurring fees)
- **Agency Unlimited Pack:** `$299` once (unlimited client builds + Playwright QA suite)
- **Machine-readable agent manifest:** https://zeroappcartkit.com/.well-known/agent.json

MIT Licensed for the standalone snippet in this repository (`sections/cartkit-free-delivery-eta.liquid`).
