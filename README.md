# Family Cart — E-commerce Storefront

A responsive demo e-commerce storefront built with **HTML5, CSS3 and Vanilla JavaScript**, suitable for a frontend developer portfolio.

## Features
- Responsive product catalogue
- Search products by name or category
- Category filters and sorting by price/name
- Shopping cart drawer
- Add, remove and update item quantities
- Automatic subtotal calculation
- Cart persistence using browser `localStorage`
- Demo checkout (no real payments)

## Technologies
HTML5 · CSS3 · Vanilla JavaScript (ES6+) · DOM manipulation · LocalStorage

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a browser, or use VS Code Live Server.
3. Try search, category filters, sorting and cart operations.

No build tools or dependencies are required. Product images are loaded from Unsplash, so an internet connection is required for photos.

## Project structure
```text
family-cart-ecommerce/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Note
This is a frontend demo. It has no backend, account system, inventory database or payment gateway. Cart contents are stored in the current browser.

## Future improvements
- Add a Node.js/Express backend and MongoDB database
- Add login, order history and product detail pages
- Add wishlist and secure payment integration

## Upload to GitHub
Create a repository named `family-cart-ecommerce`, then run these commands in this folder:
```bash
git init
git add .
git commit -m "Add Family Cart ecommerce storefront"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/family-cart-ecommerce.git
git push -u origin main
```
Replace `YOUR-USERNAME` with your GitHub username.
