# Restaurant Calculator

**A free, Bangla-first billing and sales-tracking app for restaurants, cafés and tea stalls. It runs entirely in the browser: no sign-up, no server, no installation.**

Restaurant Calculator lets small food businesses create bills in a few taps, print receipts, and keep track of daily and monthly sales. The whole application is a single HTML file, and all data is stored locally on the user's own device.

> **Live demo:** https://restaurantcalc.netlify.app/
---

## Features

### Billing
- Tap a menu item to add it to the bill; adjust quantities with `+` / `−`
- Table number and customer name or phone (optional)
- Discount as a fixed amount (৳) or a percentage
- Configurable service charge (%) and VAT (%)
- Payment methods: Cash, bKash, Nagad, Card and Due
- "Customer paid" field with quick-amount buttons and automatic change calculation
- Instant search and category filters

### Receipts
- Receipt preview for every saved bill
- Print-ready layouts for **80 mm** and **58 mm** thermal printers, or standard **A4**
- Custom restaurant name, address, phone, BIN / trade licence and footer message

### Menu management
- Ships with **53 ready-made Bangla food items** across 9 categories (rice and breads, bhorta and fry, dal, fish, meat, biryani and khichuri, snacks, sweets, drinks)
- Edit names, categories and prices inline; changes save automatically
- Add or delete items, or restore the default menu at any time

### Reports
- Filter by Today, Yesterday, Last 7 days, This month, All time, or a custom date range
- Summary cards: total bills, total sales, average bill, discounts, VAT and service charge
- Bill history with receipt lookup
- Top-selling items and a breakdown by payment method
- Export to **Excel / CSV** (UTF-8, opens correctly with Bangla text)

### Settings and data
- Bangla (১২৩) or English (123) numerals
- Dark and light themes
- One-click **backup download** and **restore** (JSON)
- Options to clear all bills or reset the app

### Responsive by design
- Works on phones of all sizes, tablets, laptops and large monitors
- Phones get a bottom tab bar and a slide-up bill panel; larger screens show the bill beside the menu
- Large tap targets on touch devices, safe-area support for notched phones

---

## Getting started

There is nothing to build or install.

**Run locally**

1. Download `index.html`.
2. Open it in any modern browser.

**Deploy**

Because the app is a single static file, it can be hosted anywhere that serves static content, including GitHub Pages, Netlify, Vercel, Cloudflare Pages and PythonAnywhere.

For Netlify or GitHub Pages, keep the file named `index.html` in the root of the repository.

---

## How it works

| Topic | Details |
| --- | --- |
| **Stack** | Plain HTML, CSS and vanilla JavaScript. No frameworks, no build step, no dependencies. |
| **Storage** | Data is saved in the browser's `localStorage` (settings, menu, bills and bill counter). |
| **Privacy** | Nothing is sent to any server. Business data never leaves the device. |
| **Fonts** | [Hind Siliguri](https://fonts.google.com/specimen/Hind+Siliguri) from Google Fonts for Bangla text; the app falls back to system fonts if offline. |
| **Icons** | Inline SVG line icons (Lucide-style), so no icon font or external request is needed. |

### Important notes on data

- Data is stored **per browser and per device**. Bills created on one phone will not appear on another computer.
- Clearing browser data or site storage deletes the records. Use **Settings → Backup download** regularly.
- To move data to another device, download a backup there and use **Backup import** on the new one.

---

## Using the app

1. **Settings:** enter your restaurant's name, address and phone, and set default VAT or service charge.
2. **Menu:** adjust item names and prices to match your restaurant.
3. **Bill:** tap items to build an order, apply discount or tax, choose the payment method, then press **Save** or **Save & Print**.
4. **Reports:** review sales by day or month and export to Excel when needed.

---

## Browser support

Current versions of Chrome, Edge, Firefox and Safari, on desktop, Android and iOS.

---

## Roadmap

- Installable app experience (PWA) with full offline support after first load
- Multi-language interface
- Optional cloud sync across devices

---

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you would like to change.

---

## License

Released under the [MIT License](LICENSE). Replace this section if you choose a different licence.

---

<p align="center">Built for small restaurants, tea stalls and cafés.</p>
