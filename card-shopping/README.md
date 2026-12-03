# Card Shopping — React Shopping Cart Prototype

A React/Vite learning project exploring product pages, navigation and shopping-cart state with React Context.

## Current implementation

- Shop route at / and cart route at /card.
- Product data in src/data/products.jsx.
- Shared cart state with add and decrement operations.
- Bootstrap styling and React Router navigation.
- The cart page currently renders a placeholder heading, rather than a complete cart or checkout experience.

## Getting started

Install Node.js compatible with Vite 6 and npm. This checkout has separate manifests at the repository root and in card-shopping/.

```bash
git clone https://github.com/MisaghMomeniB/Card-Shopping.git
cd Card-Shopping
npm install
cd card-shopping
npm install
npm run dev
```

Open the URL printed by Vite. Run npm run build to attempt a production build and npm run lint to check the source.

## Project structure

| Path | Responsibility |
| --- | --- |
| src/App.jsx | Routes and layout |
| src/context/shopContext.jsx | Cart state and actions |
| src/data/products.jsx | Product data |
| src/components/ | Navigation |
| src/pages/shop/ | Shop and product components |
| src/pages/card/ | Cart page |
| package.json | Vite scripts and React dependencies |

Paths above are relative to card-shopping/.

## Known limitations

The lowercase shopContextProvider is used as a JSX element in App.jsx. React interprets lowercase JSX tags as host elements, so rename it to ShopContextProvider and update the import and usage before relying on context propagation. Cart state is local to the session; zero-count entries remain in the array. Consolidate the split dependency manifests for reliable builds. There is no verified backend, payment integration or order persistence.

## Contributing

Use a feature branch, keep components focused and include reproduction steps or tests. Suggested next steps are correcting the provider, implementing cart rendering and totals, consolidating dependencies, and testing quantity updates.
