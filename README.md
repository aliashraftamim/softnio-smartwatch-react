# Smart Watch Product Page — React

A single-product e-commerce page for a "Classy Modern Smart Watch", built in React from a Figma design as a frontend assignment. Pick a strap colour and size, set a quantity, add items to the cart, and review them in a cart modal with running totals.

**Live preview:** https://softion-react-product-page.vercel.app

## Features

- Product gallery image that changes with the selected strap colour (purple, cyan, blue, black)
- Size selection (S / M / L / XL) with per-size pricing handled in the size selector component
- Quantity stepper with a minimum of 1
- Add-to-cart with a modal cart table — item, colour, size, quantity, line price, and grand total
- Star rating display and product meta (type, model number)
- Responsive layout — stacked on mobile, side-by-side on large screens

## Tech Stack

- React 18 with hooks (`useState`) for cart and selection state
- Vite 6 (dev server and build)
- Tailwind CSS 3 for styling
- react-icons for the rating stars
- ESLint 9 (flat config)

## Getting Started

```bash
git clone https://github.com/aliashraftamim/softion-frontend-react.git
cd softion-frontend-react
npm install
npm run dev
```

Then open the URL Vite prints (default `http://localhost:5173`).

Other scripts: `npm run build` (production build), `npm run preview`, `npm run lint`.

## Project Structure

```text
src/
├── pages/
│   └── SingleProduct.jsx   # Product page: state, layout, add-to-cart
├── components/
│   ├── CartModal.jsx       # Cart table modal with totals
│   ├── ColorRadios.jsx     # Strap colour selector (swaps product image)
│   └── SizeRadios.jsx      # Size selector
├── assets/                 # Watch images and icons
├── App.jsx
└── main.jsx
```

## Notes

This is a frontend-only assignment build: product data is hard-coded in the page component and the cart lives in React state (nothing is persisted or sent to a server). A vanilla HTML/CSS/JS version of the same design lives in the [Softnio-frontend-task](https://github.com/aliashraftamim/Softnio-frontend-task) repository.
