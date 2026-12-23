# Whisked with Love — Astro starter

A WhatsApp-first bakery website using the supplied bakery logo and replaceable product-photo placeholders.

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Before launch
1. The WhatsApp ordering number is confirmed as `27792649702` (079 264 9702).
2. Replace product names, descriptions and prices in `src/data/products.js` with the bakery's real menu.
3. Replace the photo placeholders by adding image files under `public/images/` and setting each product's `image` value.
4. Collection is at Lemo Mall. Delivery is available for an additional fee; confirm the delivery fee, service area, hours and ordering lead times before publishing.
5. The site does not process payments or collect orders directly. Every order action opens WhatsApp with a pre-filled message.

## Future online shop
Products are stored separately in `src/data/products.js`. The WhatsApp enquiry links can later be replaced or supplemented with cart and checkout actions without rebuilding the visual catalogue.
