# VastraDesk — Order Tracker for WhatsApp & Instagram Sellers in India

VastraDesk is a free, web-only order tracker for ethnic clothing sellers who sell on WhatsApp and Instagram. It helps sellers confirm COD orders before packing, check UPI payment proofs, catch duplicate UTRs, and track pending money and dispatch — without signup, login, or bank linking.

**Live app:** https://vastradesk-app.pages.dev/

## Features
- COD confirmation queue with pack-block until the buyer confirms
- UPI payment proof checklist with duplicate-UTR warning
- Pending payments and dispatch desk
- Starts empty — no demo data, no fake orders
- Private on-device storage (localStorage): orders stay on the seller's own phone/browser
- Export/import backup and delete-all-data controls
- Mobile-first web app, works on phone and desktop

## Run locally
Open `index.html` in any modern browser, or serve the folder:
```bash
python3 -m http.server 8000
```

## Status
Free Beta, live. Pro plan planned; payment is not active yet.

Built by [Divyesh Builds](https://github.com/divyeshbuilds).
