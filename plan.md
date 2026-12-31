# ShopEase build plan

## Problem and approach

Turn the current React/Vite starter into a beginner-sized, responsive stationery-and-gadgets shop for college students. The repository currently has the starter screen, React 19 and Vite, but no Tailwind, router, or store data. Add Tailwind and React Router, keep the catalog in a local JSON file, and keep only demo cart/session/order state in localStorage. Login and checkout are simulations; do not collect or persist passwords or payment data.

Include order history because it is part of `project-brief.md`. Build and verify a small end-to-end shopping flow before spending time on visual polish. The time budget is 45 hours total (3 hours/week for 15 weeks), so avoid backend, real payments, and optional features. The account flow is demo sign-in/out only; signup, password reset, and account settings are out of scope.

## Suggested folder structure

```text
src/
  app/
    App.jsx                 # Router and shared app shell
    StoreContext.jsx        # One small shared context with focused actions
  components/
    Header.jsx
    Footer.jsx
    ProductCard.jsx
    ProductGrid.jsx
    SearchAndFilters.jsx
    QuantityControl.jsx
    CartItem.jsx
    ProtectedRoute.jsx      # Restrict checkout/orders to demo sign-in
  data/
    products.json           # Static catalog
  pages/
    HomePage.jsx
    ProductListPage.jsx
    ProductDetailPage.jsx
    CartPage.jsx
    CheckoutPage.jsx
    LoginPage.jsx
    OrderHistoryPage.jsx
    OrderConfirmationPage.jsx
    NotFoundPage.jsx
  utils/
    currency.js
    storage.js              # Safe, small localStorage read/write helpers
  index.css                 # Tailwind directives/import and global styles
  main.jsx                  # React entry point
```

Keep the current `src/App.css` only if a small amount of global CSS remains useful; avoid maintaining two competing styling systems. Add tests only for core behaviors that are easy to break, such as totals and cart persistence, if a test setup is introduced.

## Component and page responsibilities

- **Shared shell:** `Header` (navigation and cart count), `Footer`, `NotFoundPage`.
- **Discovery:** `HomePage` (hero and featured products), `ProductListPage` (search, category/price filters, sort), `ProductDetailPage` (details and add-to-cart), `ProductCard`, `ProductGrid`, `SearchAndFilters`.
- **Shopping:** `CartPage`, `CartItem`, `QuantityControl` (quantity changes/removal/empty state), `CheckoutPage` (validated form and simulated order placement), and `OrderConfirmationPage` (order ID and summary after success).
- **Demo account/history:** `LoginPage` (demo sign-in/out only), `ProtectedRoute`, `OrderHistoryPage` (past locally stored orders, with a device-local/not-private notice).
- **State/utilities:** one small `StoreContext` using built-in React state and focused actions exposes cart, item count, subtotal, add/update/remove/clear actions, demo user, and orders; no external state library. `currency.js` formats INR; `storage.js` handles JSON serialization and malformed stored data with a visible/resettable fallback rather than crashing.
- **Product list on mobile:** keep search and stacked filter controls above the grid; do not add a filter drawer.

## Data model

- **Product** (from `products.json`): `{ id, slug, name, category, description, priceInPaise, image, stock, featured }`. Use integer paise for reliable money arithmetic; format as INR for display.
- **CartItem** (localStorage): `{ productId, quantity }`. Resolve product details from the catalog; validate positive quantities and enforce available stock.
- **DemoUser** (localStorage): `{ name, email }`. No password or authentication claim; signing in is a local demo convenience, not privacy protection.
- **Order** (localStorage): `{ id, createdAt, customer: { name, email }, items: [{ productId, name, unitPriceInPaise, quantity }], totalInPaise }`. Do not persist the entered shipping address. Store item snapshots so order history remains readable if the catalog later changes.

Use versioned storage keys (for example, `shopease.cart.v1`, `shopease.user.v1`, `shopease.orders.v1`). If storage is unavailable or invalid, show a clear message and keep the app usable for the current visit. Make clear in the UI that checkout does not charge or place a real order, and that order history is device-local and not private. Fixed catalog stock is only a per-item cart quantity cap; simulated orders do not decrement it.

## Build order: 15 weeks, 3 hours each

1. **Project setup:** confirm the starter runs; add Tailwind and React Router; remove the Vite demo screen.
2. **App frame:** create routes, shared header/footer, basic mobile-first page layout, and not-found route.
3. **Catalog data/cards:** define a small realistic catalog in JSON; build currency formatting and reusable product cards.
4. **Home and product list:** render featured items and the full product grid.
5. **Find products:** add search, category and price filters, sorting, and a useful no-results state; stack controls above the grid on mobile.
6. **Product details:** implement slug-based detail pages, missing-product state, and add-to-cart.
7. **Cart state:** implement shared cart actions, item count/subtotal, and localStorage persistence.
8. **Cart page:** support quantity edits, removal, empty state, and stock/quantity validation.
9. **Demo login:** implement a clearly labeled local-only sign-in/out flow without storing passwords.
10. **Checkout and confirmation:** build a small validated contact/address form; on success save a simulated order without its shipping address and navigate to a dedicated confirmation route showing the order ID and summary. Prevent double submission; refresh should resolve the saved order, and an unknown order ID should lead to a clear not-found/history state.
11. **Order history:** list locally stored orders and empty state; gate checkout/history behind demo sign-in while clearly stating that this does not make browser-stored data private.
12. **Responsive/accessibility pass:** verify keyboard-operable flows, semantic headings/landmarks, visible focus, labeled inputs, sufficient contrast, meaningful image alt text, and announced form/cart errors at narrow and wide layouts.
13. **Flow testing:** manually test browse → detail → cart → login → checkout → history, plus refresh/persistence and empty/error states.
14. **Fix and polish:** address issues found, tighten spacing/content, run lint and production build.
15. **Release/demo:** deploy the static Vite build (for example, to a static host), test deep-link refreshes, and prepare a short walkthrough.

## Risks and mitigations

- **No backend:** orders and demo identity exist only in one browser and are editable; label the experience as a prototype and never imply real authentication or payment.
- **Local demo sign-in is not privacy:** the sign-in gate only demonstrates a flow; it does not secure history or localStorage. Clearly disclose this and avoid saving shipping addresses.
- **localStorage failures or stale data:** storage can be blocked, cleared, malformed, or out of date; validate parsed values, use versioned keys, and provide a recoverable message/reset path.
- **Cart/catalog mismatch:** product IDs may be missing; guard missing products, enforce positive quantities and the fixed per-item cap, and calculate totals from integer paise. Do not present local values as live inventory or decrement stock after demo orders.
- **Duplicate checkout or confirmation refresh:** prevent repeated submission, persist the order before clearing the cart, and load confirmation by saved order ID so refresh does not create another order.
- **Direct-link refreshes:** static hosts may return 404 for nested routes; configure SPA fallback and verify product-detail deep links after deployment.
- **Beginner/time constraints:** styling and edge cases can consume the 45-hour budget; complete the simplest end-to-end flow first, keep the catalog small, and defer wishlists, reviews, admin tools, backend, and real payment/auth.
- **Accessibility/responsive regressions:** test keyboard navigation, visible focus, form labels, and a narrow viewport throughout rather than only at the end.

## Notes

- Existing reference material includes the wireframes under `src/wireframes/` and `docs/wireframes/`; review them while building but do not let unimplemented screens expand scope.
- The exact Tailwind setup should follow the current Vite-compatible Tailwind integration when implementation begins; confirm package compatibility then.
