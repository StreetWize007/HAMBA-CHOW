# Shisa — Food Delivery PWA

A premium, installable South African food delivery web app. Built as a single-page PWA — no backend, no build step, no API keys.

## Features

- Browse restaurants by category, search, and sort by rating
- Customise menu items (size, extras, kitchen notes)
- Persistent cart, favourites, orders, and tip (`localStorage`)
- Checkout with delivery/collect toggle, payment method, and promo codes
- Live rider tracking on a real Leaflet + OpenStreetMap map
- Installable to home screen (PWA manifest + service worker)
- Offline-capable app shell

## Run locally

```bash
npx serve .
# or
python3 -m http.server 8080