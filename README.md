# Trailhead Gear — Hydrogen Storefront

A Shopify Hydrogen storefront for Trailhead Gear, built with React Router 7, Shopify Storefront API, and the Oxygen hosting platform.

## Live storefront

**Shopify Oxygen preview:**

https://01m9h8engqz1089frn7kpzkc2n-3ccf0add3069645f04ca.myshopify.dev/

**Shopify development store:**

https://trailhead-gear-wl6jcy09.myshopify.com/

## Technology

- Shopify Hydrogen
- React Router 7 (framework mode)
- TypeScript
- Vite and Mini Oxygen
- Shopify Storefront API
- Shopify Customer Accounts
- Shopify Cart and checkout integration

## Storefront features

- Homepage with editorial hero, featured products and collection links.
- Product detail pages with product images, variants and add-to-cart functionality.
- Collection browsing, filtering, sorting and pagination.
- Product search and predictive search.
- Shopping cart and Shopify checkout integration.
- Customer account sign-in and order history support.
- Responsive shared layout with navigation and footer.
- Shopify analytics and customer consent banner.

## Main routes

| Route | Description |
|---|---|
| `/` | Storefront homepage |
| `/collections` | All collections |
| `/collections/:handle` | Individual collection |
| `/products/:handle` | Product details |
| `/search` | Product search |
| `/cart` | Shopping cart |
| `/account` | Customer account |

## Assignment 14.4 implementation

The current implementation includes:

- South African analytics consent configuration (`ZA`).
- Image dimension improvements across key storefront components.
- Updated homepage, collection and product image handling.
- Production build and TypeScript validation.
- Shopify Oxygen deployment.
- Lighthouse performance testing on the homepage, collections and product pages.

See [Assignment 14.4 Submission Status](docs/ASSIGNMENT-14-4-SUBMISSION.md) for the implementation record, validation results and remaining demonstration work.

## Getting started

### Requirements

- Node.js 22 (22.12 or later) or Node.js 24.
- npm.
- Access to a Shopify development store for live-store testing.

### Install dependencies

```bash
npm install
```

### Run the mock storefront

```bash
cp .env.example .env
```

Set `MOCK_SHOP=1` in `.env`, then run:

```bash
npm run dev
```

### Run against the Shopify store

Link the Hydrogen storefront and retrieve its environment variables:

```bash
npx shopify hydrogen link
npx shopify hydrogen env pull
npm run dev
```

Keep private credentials in environment variables. Never commit `.env` files, private Storefront API tokens, or other secrets.

### Local HTTPS

Customer Account OAuth requires trusted local HTTPS:

```bash
npm run dev:https
```

Open:

https://local.tryhydrogen.dev:5173

## Available scripts

| Command | Description |
|---|---|
| `npm run dev` | Start local development server |
| `npm run dev:https` | Start local development with HTTPS |
| `npm run build` | Build the production storefront |
| `npm run preview` | Preview the production build |
| `npm run deploy` | Deploy to Shopify Oxygen |
| `npm run typecheck` | Run React Router type generation and TypeScript checks |

## Project structure

```text
app/
  components/   Shared storefront components
  lib/          Storefront utilities and data helpers
  routes/       Application routes
  tokens.css    Design tokens and styling
public/         Static assets
docs/           Project and assignment documentation
```

## Repository and contribution

Repository:

https://github.com/ThatoGoodwill/trailhead-storefront

Assignment 14.4 implementation pull request:

https://github.com/ThatoGoodwill/trailhead-storefront/pull/1

The implementation pull request has been merged into `main`. Further improvements and outstanding assignment demonstration requirements will be recorded in subsequent commits.

## License

MIT — see [LICENSE](./LICENSE).
