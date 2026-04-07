# Farnell E-Commerce Prototype

A high-fidelity interactive prototype of a Farnell/Avnet-style electronics e-commerce site, built for user testing the "added to basket" flow.

---

## Pages & Routes

| Route | Page | Description |
|---|---|---|
| `/` | Home | Homepage with hero, categories, featured manufacturers |
| `/search?q=USB2HAB50CM` | USB Cable PLP | Product listing for USB 2.0 cables |
| `/search?q=MCWR08X4301FTL` | Resistor PLP | Product listing for 0805 SMD resistors |
| `/search?q=BM05B-ACHSS-A-GAN-ETF(LF)(SN)` | Connector PLP | Product listing for JST ACH connectors |
| `/search?q=MPS751RLRAG` | Transistor PLP | Product listing for PNP transistors (hardcoded Figma data) |
| `/product/usb2hab50cm` | USB Cable PDP | StarTech.com USB 2.0 A-to-B cable |
| `/product/mcwr08x4301ftl` | Resistor PDP | Multicomp Pro 430Ω 0805 resistor |
| `/product/bm05b-achss` | Connector PDP | JST ACH 5-contact SMD connector |
| `/product/mps751rlrag` | Transistor PDP | ONSEMI MPS751RLRAG PNP transistor |

---

## Key Architecture

### Product Listing Page (PLP)
- **`imports/Frame3.tsx`** — main PLP component (~3900 lines, Figma-generated)
- **`app/components/Frame3WithData.tsx`** — wraps Frame3 with a `ProductListContext` config
- **`app/components/Frame3WithNavigation.tsx`** — wraps Frame3 for the hardcoded transistor data
- **`app/pages/ProductList.tsx`** — resolves search query to the right config
- **`imports/Frame3.tsx` exports:**
  - `PlpPageConfig` interface — breadcrumbs, searchTerm, attrHeaders, rows, filters
  - `PlpRowData` interface — partNo, productId, image, description, attrs, priceBreaks, etc.
  - `ProductListContext` — React context consumed inside Frame3

### Product Detail Page (PDP)
- **`imports/Frame1578.tsx`** — main PDP component (~9000 lines, Figma-generated, self-contained)
- **`imports/PdpContext.ts`** — shared context: partNo, description, manufacturer, orderCode, orderCodes, priceBreaks, image
- Each product has its own page file that provides `PdpContext.Provider`:
  - `app/pages/ProductDetailUSB.tsx`
  - `app/pages/ProductDetailResistor.tsx`
  - `app/pages/ProductDetailConnector.tsx`
  - `app/pages/ProductDetail.tsx` (transistor, minimal overrides)

### Added to Basket Toast
- **`imports/NotificationsToast.tsx`** — toast component
- Triggered by clicking `[data-name="matts/button"]` in the PDP
- Shows product image, name, quantity, price, and total
- Each product page passes its own `productData` (including image) to the toast

---

## Manufacturer Logos
Stored in `public/images/`, wired up in `Frame1578.tsx` via `MANUFACTURER_LOGOS` map:

| Manufacturer | File |
|---|---|
| ONSEMI | `onsemi-logo.png` |
| JST | `jst-logo.jpeg` |
| Multicomp Pro | `multicomp-pro-logo.png` |
| StarTech.com | `startech-logo.png` |

---

## Product Images
| Product | PDP image | PLP image |
|---|---|---|
| MPS751RLRAG | `transistor.jpg` (via Figma asset map) | `to92-transistor.jpeg` |
| USB2HAB50CM | `usb-cable.webp` | `usb-cable.webp` |
| MCWR08X4301FTL | `resistor.jpg` | `resistor.jpg` |
| BM05B-ACHSS | `jst-connector.jpg` | `jst-connector.jpg` |

---

## Dynamic Filters
Each PLP config has a `filters: string[]` array that drives the filter bar.
Falls back to transistor/MOSFET filter names if not provided.

---

## Vite Config
**`vite.config.ts`** includes a custom `figmaAssetPlugin` that maps `figma:asset/<hash>.png` imports to real local images in `public/images/`.

---

## Tech Stack
- React 19 + TypeScript
- React Router v7
- Tailwind CSS v4
- Vite
- Lucide React (icons)

---

## Adding a New Product

1. Add a new `PlpPageConfig` to `app/pages/ProductList.tsx` and update `resolveConfig()`
2. Add a new route in `app/routes.ts`
3. Create `app/pages/ProductDetail[Name].tsx` with a `PdpContext.Provider`
4. Add product image to `public/images/`
5. Add manufacturer logo to `MANUFACTURER_LOGOS` in `imports/Frame1578.tsx` if needed
