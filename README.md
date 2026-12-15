<!-- portfolio
title: Greenhouse Management System
category: Web application
badge: ?? Plant & Fruit Storefront + Admin
summary: A static greenhouse storefront with a fruit, plant and flower catalogue, cart and billing flow, browser-local user accounts and an admin dashboard for order management, all stored in IndexedDB.
tags: HTML, CSS, JavaScript, IndexedDB
link: https://pravinga513.github.io/GreenHouseProject/
linktext: Visit live site
-->
# Greenhouse Management System

A browser-based nursery and produce storefront with a product catalogue, shopping cart, customer registration/login, order billing and an admin dashboard — built entirely with static HTML, CSS and JavaScript using IndexedDB for local storage.

[Live Demo](https://pravinga513.github.io/GreenHouseProject/) · [GitHub Repository](https://github.com/pravinga513/GreenHouseProject)

## Application Preview

### Home Page

![Greenhouse Management System home page with hero banner and featured products](assets/screenshots/home.png)

### Product Catalogue

![Greenhouse Management System products page showing fruit and plant cards with prices and Add to Cart buttons](assets/screenshots/products.png)

## Overview

The project is a multi-page static site (`index.html`, `product.html`, `billing.html`, `login.html`, `register.html`, `admin.html`, plus about/features/contact pages). Product data and page copy are defined in the HTML, while users, carts and orders are stored locally in the browser's IndexedDB database (`greenhouseDB`). There is no backend server.

## Features

- **Product catalogue** — fruits, plants and flowers with images, INR prices and category sections on `product.html`; featured products on the home page.
- **Shopping cart** — add products to the cart, persist cart items in IndexedDB and show a live cart count in the navigation.
- **Billing & orders** — `billing.html` and `billing.js` let logged-in customers review cart quantities, change quantities or remove items, and save an order with customer details.
- **User registration & login** — `register.html` and `login.html` create and verify local accounts in IndexedDB (`users` store) and track the logged-in user; the navbar switches between Login and Logout.
- **Admin dashboard** — separate admin login on `admin.html` with order count cards (total, completed, cancelled, pending and this-month orders), an orders table, product filter, order-status updates and JSON export/import of stored data.
- **Contact page** — contact form with client-side success message (simulated submission, no backend mail service).
- **Informational pages** — About and Features pages with consistent header/navigation/footer styling.
- **Responsive layout** — shared `styles.css` with mobile-friendly navigation and product grid.

## Tech Stack

| Area | Technology |
|---|---|
| Markup & styling | HTML5, CSS3 (`styles.css`) |
| Logic | Vanilla JavaScript (`script.js`, `billing.js`, inline page scripts) |
| Browser database | IndexedDB (`greenhouseDB`: `users`, `cart`, `orders` stores) |
| Admin session flag | `localStorage` (`isAdminLoggedIn`) |
| Product images | Local JPG assets in `Img/` |
| Hosting | GitHub Pages |

## How It Works

```text
Customer pages (index / product / login / register)
        │  addToCart(), registerUser(), loginUser()
        ▼
IndexedDB "greenhouseDB"
  ├── users   (username, password, isLoggedIn)
  ├── cart    (product id, name, price, image)
  └── orders  (order id, date, customer details, products)
        ▲
        │  displayAllOrders(), updateOrderStatus(), exportData()/importData()
Admin page (admin.html)
```

1. Shoppers browse products and add them to the cart; the navbar counter updates from the IndexedDB `cart` store.
2. Registering creates a local user record; logging in marks that user as logged in.
3. In billing, logged-in users adjust quantities and confirm an order, which saves the order details to IndexedDB and clears the cart.
4. The admin logs in to view dashboard totals, filter orders by product, change order statuses and export or import the stored data as JSON.

> **Demo notice:** All accounts, carts and orders live only in the current browser's IndexedDB, passwords are stored as plain local values and the admin check runs client-side with hardcoded credentials in the page source. This project is an academic front-end demonstration — do not use it with real customer data or as production authentication. For a real deployment, move auth, orders and admin operations to a server with hashed passwords and proper access control.

## Project Structure

```text
GreenHouseProject/
├── index.html            # Home page with featured products
├── about.html
├── features.html
├── product.html          # Full product catalogue
├── contact.html
├── billing.html          # Cart and order confirmation
├── login.html
├── register.html
├── admin.html            # Admin login and dashboard
├── script.js             # Shared cart, login state and IndexedDB helpers
├── billing.js            # Billing page logic
├── styles.css            # Shared styles
├── Img/                  # Product, hero and banner images
├── assets/
│   └── screenshots/
│       ├── home.png
│       └── products.png
└── README.md
```

## Run Locally

No build or install step is required.

```bash
git clone https://github.com/pravinga513/GreenHouseProject.git
cd GreenHouseProject
```

Open `index.html` in a modern browser, or serve the folder over HTTP (recommended so IndexedDB and all pages behave consistently):

```bash
npx serve .
```

## Author

**Pravin Gaikwad**

- Portfolio: [portfolio.pg513.in](https://portfolio.pg513.in/)
- GitHub: [@pravinga513](https://github.com/pravinga513)
- LinkedIn: [pravinga513](https://www.linkedin.com/in/pravinga513/)

---

*Greenhouse Management System — a static plant and produce shop demo with cart, local accounts and an admin dashboard.*
