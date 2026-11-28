# CartIQ — Smart Shopping Cart Pro

A specialized, responsive smart-shopping-cart front-end built with HTML, CSS and vanilla JavaScript.

## Run locally
1. Extract `cartiq_smart_cart_pro.zip`.
2. Open `index.html` in Chrome, Edge or Firefox.
3. No package installation is needed.

For camera barcode scanning, run from `localhost` or HTTPS and grant camera permission. Example: `python -m http.server 8000` from this folder, then open `http://localhost:8000`.

## Specialized features
- Product catalogue with category filters, live search and product codes
- Voice product search (browser Web Speech API where supported)
- Camera barcode scanning (BarcodeDetector API where supported); manual code fallback
- Smart cart with quantity controls, remove and clear
- Smart recommendations based on basket contents
- Selected-item deal savings plus SMART10 coupon for 10% off
- Configurable trip budget with live progress and overspend warning
- Shopping checklist with completion tracking and add-to-cart matching
- Store aisle guide by product category
- Spending insights with category breakdown and personalized tips
- Session activity log
- Dark mode
- Checkout review, simulated order confirmation and receipt
- Persistent cart, list, budget, activity and theme using localStorage
- Responsive desktop, tablet and mobile UI

## Demo product codes
2001–2016. Enter one in Smart Cart → Quick scan & add.

## Important scope
This is a feature-rich front-end prototype. The catalogue, offers, aisle locations and inventory are sample data stored in `app.js`. Barcode scanning uses browser APIs and may not be supported by every browser/device; the camera requires HTTPS or localhost. Voice search depends on browser support. There is no real store inventory connection, RFID hardware, cloud sync, user authentication, backend database or payment gateway. Checkout is simulated and does not charge money.
