# Bafakyi Cattle Products — Website Upgrade

A responsive multi-page website for Bafakyi Cattle Products, built with HTML, CSS and vanilla JavaScript.

## Pages
- `index.html` — Home page
- `about.html` — About the business
- `products.html` — Product catalogue, category filters, individual prices and WhatsApp order links
- `farm.html` — Farm and livestock management information
- `contact.html` — Phone and WhatsApp contact details

## Folder structure
```text
bafakyi-cattle-products/
├── index.html
├── about.html
├── products.html
├── farm.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## Run the website in VS Code
1. Extract the ZIP file.
2. Open the extracted `bafakyi-cattle-products` folder in Visual Studio Code.
3. Open `index.html` in a browser, or install the **Live Server** extension and select **Open with Live Server**.
4. Use the navigation menu to visit the other pages.

## Product prices
The catalogue currently displays suggested indicative prices in UGX:
- Fresh cow milk — UGX 3,500 per litre
- Beef — UGX 22,000 per kg
- Yoghurt — UGX 3,500 per 500 ml
- Ghee — UGX 20,000 per 500 g
- Cattle hides and skins — UGX 30,000 per piece
- Animal feeds — UGX 30,000 per 10 kg pack
- Live cattle and breeding bulls/heifers — price on request

**Important:** These are suggested display estimates, not verified supplier quotations. Confirm actual prices, pack sizes, stock and delivery charges with the business before publishing the site to customers. Live cattle and breeding stock are left as quote-based products because prices depend on the animal.

## WhatsApp ordering
The order buttons open WhatsApp for **+256 785 686951** (local format: **0785 686951**) and prefill a message naming the selected product. Customers still need to press Send in WhatsApp. The site does not process payments or confirm stock automatically.

## Images and internet access
Product and farm photography currently loads from Unsplash, and the font loads from Google Fonts. An internet connection is required for these remote assets. Replace the image URLs with licensed business photography when available.

## Before going live
- Verify all product prices, units and product availability.
- Confirm the correct business phone number and contact details.
- Replace any illustrative images with photographs the business has permission to use.
- Test every page and WhatsApp link on a phone.
- This is a front-end website; online payments, customer accounts, admin inventory and order management require a secure backend and payment-provider integration.
