<h1 align="center">Amerce</h1>

<p align="center">
  A responsive e-commerce clothing storefront built with React and Vite.
</p>

<p align="center">
  <a href="https://value-clothes-e-commerce-prj.vercel.app/"><b>View Live Demo</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white" alt="React Router" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/Material_UI-007FFF?logo=mui&logoColor=white" alt="Material UI" />
  <img src="https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white" alt="Vercel" />
</p>

<!-- Optional: add a demo GIF here later
<p align="center">
  <img src="./screenshots/demo.gif" alt="Amerce demo" width="90%" />
</p>
-->

## About

Amerce is a portfolio project that covers the main front-end flows of an online shop: browsing, filtering and sorting products, product details, a persistent shopping cart, a wishlist, checkout, and account pages.

## Screenshots

<p align="center">
  <img src="https://placehold.co/1200x700.png?text=Home+Page" alt="Home page" width="49%" />
  <img src="https://placehold.co/1200x700.png?text=Shop+Page" alt="Shop page" width="49%" />
</p>
<p align="center">
  <img src="https://placehold.co/1200x700.png?text=Product+Details" alt="Product details page" width="49%" />
  <img src="https://placehold.co/1200x700.png?text=Shopping+Cart" alt="Shopping cart" width="49%" />
</p>

## Features

### Shopping
- **Shop page** with product grid, 2/3/4-column layout toggle, and pagination (14 products per page)
- **Filtering and sorting**: category, price range, rating threshold, title search, and sort by price or rating, with a mobile filter drawer
- **Product details** with dynamic routing (`/productDetails/:id`), thumbnail gallery, and related products
- **Quick Add** from the product card, which opens the cart drawer
- **Shopping cart** with a slide-in drawer and a full cart page (add, increase, decrease, remove, totals), saved in `localStorage`
- **Wishlist** with toggle on products and a dedicated page, saved in `localStorage`
- **Checkout** with client-side form validation and payment-method selection

### Account and content
- **Account** area with tabs, order status filtering, and a settings form saved to `localStorage`
- **Blog** list with pagination and single post pages (`/blog-single/:id`)
- **Contact** form with client-side validation and an embedded map
- **Home page** with carousel, banners, categories, services, and testimonials driven by local JSON data
- Invoice, About, Login, and 404 pages

### General
- Responsive layout built with Bootstrap, React Bootstrap, and custom CSS media queries
- Loading and error states for the product API

## Tech Stack

| Area | Tools |
|---|---|
| Framework and build | React 19, Vite 8 |
| Routing | React Router DOM 7 |
| State | React Context API and custom hooks |
| UI | Bootstrap 5, React Bootstrap, Material UI (MUI), Emotion |
| Sliders | Swiper |
| Icons | Font Awesome, Bootstrap Icons, flag-icons |
| HTTP | Axios |
| Data | [Fake Store API](https://fakestoreapi.com) and local JSON files |
| Tooling | ESLint |
| Deployment | Vercel |

## Getting Started

**Prerequisites:** Node.js 18+ and npm.

```bash
# 1. Clone the repository
git clone https://github.com/hazem-mohamed-ismail/amerce-clothes-ecommerce.git

# 2. Go into the project folder
cd amerce-clothes-ecommerce

# 3. Install dependencies
npm install

# 4. Start the dev server
npm run dev
```

The app will be available at `http://localhost:5173`. No environment variables are required.

### Available scripts

| Script | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Routes

| Path | Page |
|---|---|
| `/` | Home |
| `/shop-left-sidebar` | Shop |
| `/productDetails/:id` | Product details |
| `/shopping-cart` | Cart |
| `/checkout` | Checkout |
| `/wishlist` | Wishlist |
| `/account` | Account |
| `/invoice` | Invoice |
| `/blog` | Blog |
| `/blog-single/:id` | Blog post |
| `/about` | About |
| `/contact` | Contact |
| `/login` | Login |
| `*` | 404 page |

## Project Structure

```
src/
├── assets/        # Local images, icons, and payment logos
├── components/    # UI components grouped by feature
│   ├── About/  Account/  BlogPage/  BlogSingle/  CheckOut/
│   ├── common/        # ProductCard, ShoppingCartDrawer, PageHeader, MessageForm...
│   ├── home/  layout/  ProductPage/  ShoppingCart/  ShoppingPage/
├── context/       # CartSystem, SideNavCart, WishlistSystem, ProductFromApi
├── data/          # Static JSON (blogPosts, banners, categories, team, testimonials...)
├── pages/         # Route-level pages
├── App.jsx        # App shell and route definitions
└── main.jsx       # Entry point and context providers
```

### State management

Four Context providers are mounted in `main.jsx`:

- **ShoppingCartProvider**: cart items and quantity actions (persisted to `localStorage`)
- **SideNavCartProvider**: cart drawer visibility
- **WishlistProvider**: wishlist items (persisted to `localStorage`)
- **ProductFromApi**: fetches products from Fake Store API with loading and error states

## Known Limitations

This is a front-end project, so some parts are presentation-only:

- No backend, database, or real authentication (the login form is UI only)
- Checkout validates the form but does not create an order or process payment
- Product color/size selectors do not affect the cart yet
- Invoice and account order data are sample data
- Contact and newsletter forms do not send anything
- Product data depends on the external Fake Store API


## Author

**Hazem Mohamed Ismail** — Frontend Developer (React.js), Cairo, Egypt

- GitHub: [@hazem-mohamed-ismail](https://github.com/hazem-mohamed-ismail)
- LinkedIn: [Hazem Mohamed Ismail](https://www.linkedin.com/in/hazem-mohamed-ismail-219134272/)
