# Apex Sports Store

A responsive front-end sports e-commerce demo built with **HTML5, CSS3 and vanilla JavaScript**.

## Features

- Responsive home page and product catalogue
- Product search and category filtering
- Add to cart, quantity controls, remove items and cart totals
- Demo checkout that creates an order and updates stock
- Customer registration with browser-side validation
- Order history, inventory management and admin overview
- Persistent demo data using `localStorage`
- No build tools, frameworks or backend required

## Run locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern browser.

For a local development server, you can also use the VS Code **Live Server** extension and choose **Open with Live Server** on `index.html`.

## Publish with GitHub Pages

1. Create a public GitHub repository named `apex-sports-store`.
2. Upload the contents of this folder (not the ZIP file itself).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages section.

## Project structure

```text
apex-sports-store/
├── assets/              # Product and banner images
├── index.html           # Home page
├── product.html         # Product catalogue
├── customer.html        # Customer registration
├── cart.html            # Shopping cart and demo checkout
├── orders.html          # Order history
├── inventory.html       # Inventory management
├── admin.html           # Admin dashboard
├── styles.css           # Shared responsive styling
├── app.js               # Product data and application logic
└── README.md
```

## Demo limitations

This is a **front-end portfolio project**, not a production store. Customer profiles, cart contents, orders and stock changes are saved only in the current browser using `localStorage`. They are not sent to a server and will not sync across devices. Checkout is simulated; no real payment, shipping, authentication or server-side security is implemented. Do not enter real passwords or sensitive personal information.

## Built with

- HTML5
- CSS3
- JavaScript (ES6)
- Browser `localStorage`
