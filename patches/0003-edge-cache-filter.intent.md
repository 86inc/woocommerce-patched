# Intent: edge-cache personalization filter

Upstream: [#64289](https://github.com/woocommerce/woocommerce/pull/64289)

## Must achieve

- `HydrationUtil::should_hydrate( $namespace )` decides whether server-rendered output embeds per-user data. The default is request-aware: true when the user is logged in or the cart is not empty. The filter `woocommerce_embed_personalized_data` receives the default and the block or store namespace.
- When it returns false, blocks emit neutral markup safe for a shared cache, and per-user data loads on the client:
  - Cart, Checkout, Mini-Cart (and its footer and title counter), and Product Button render empty-cart state and no item counts.
  - `BlocksSharedState` provides the empty cart schema instead of the real cart.
  - Product Collections that reference the cart (cross-sells and upsells, including in the Mini-Cart drawer) get no cart product IDs (`ProductCollection\Utils::get_cart_product_ids()`).
  - Checkout renders `CheckoutSkeleton` until the `getCheckoutData` resolver has loaded `GET /wc/store/v1/checkout?__experimental_calc_totals=true`, which returns `__experimentalCart`.
- The `getCheckoutData` resolver only fetches on non-hydrated pages. It skips when the `checkoutData` setting was preloaded, not only when the order ID is above 0: `GET /checkout` never creates a draft order, so hydrated pages usually have order ID 0.
- `__experimental_calc_totals` recalculates cart totals on both GET paths: with an existing draft order (the response gains `__experimentalCart`) and without one (the no-order response always embeds `__experimentalCart`).
- When another request changed the persisted session (upstream's `has_persisted_session_changed()`, 11.3.2+), GET skips that recalculation so it never saves stale cart data over the newer session; the cart is still returned.
- The iAPI cart store mirrors `GET /cart` responses into the `wc/store/cart` data store (`pushCartToReduxStore`, which sets `window.wcIapiCartHydrated`), and mirrors response nonces into apiFetch (`pushNonceToApiFetchMiddleware`). It does not mirror mutation results: the `wc-blocks_store_sync_required` event already resyncs the data store, and mirroring as well fires `experimental__woocommerce_blocks-cart-updated` twice.
- The cart-reference refresh for Product Collections (`cart-reference-frontend.ts`) takes its baseline from the first fetched cart (`waitForInitialCart`), not the server-rendered one, so a page rendered with an empty cart does not refetch itself on every view.

## Must not change

- `WC_Cache_Helper::prevent_caching()` and the no-cache headers on cart, checkout, and account pages. Hosts strip those themselves via `wp_headers`.
- Output when the filter is not used: logged-in and non-empty-cart requests render exactly as vanilla WooCommerce, with no extra Store API requests on page load.
- Plugin version or database migrations.

## Watch upstream

- Anything reading `WC()->cart` or cart counts in `src/Blocks/BlockTypes/`, including `ProductCollection/` cart references.
- New blocks with `supports.interactivity` that render per-user data server-side.
- `src/StoreApi/Routes/V1/Checkout.php`, the GET route and `__experimental_calc_totals`.
- `client/blocks/packages/public-api/block-data/checkout/` and `.../cart/resolvers.ts` (moved from `assets/js/data/` in [#66974](https://github.com/woocommerce/woocommerce/pull/66974)).
- `client/blocks/assets/js/base/stores/woocommerce/cart.ts`.

## Tests

- PHPUnit: `tests/php/src/Blocks/Utils/BlocksSharedStateTest.php`, `test_get_without_draft_order_calc_totals_recalculates_cart` and `test_get_calc_totals_skips_recalculation_when_persisted_session_changed` in `tests/php/src/Blocks/StoreApi/Routes/Checkout.php`.
- Jest: `packages/public-api/block-data/checkout/test/resolvers.ts`, `.../checkout/test/reducer.ts`.
- Smoke test: an anonymous visitor with a non-empty cart, with the filter returning false, gets no cart JSON or item counts in the cart page or product page HTML.
