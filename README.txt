MR.NOVAA MEN'S FASHION — storefront preview

This version follows the user's supplied luxury fashion storefront reference, adapted for MR.NOVAA men's fashion:
- Deep-purple left category sidebar (collapses to a horizontal category strip on mobile)
- Slim announcement bar and clean fashion-store header
- Search, account, wishlist and cart links
- Editorial lavender hero banner with serif headline
- Shipping/returns/payment/service highlights
- Six men's category tiles
- New Arrivals and Made-to-Measure promotional panels
- Compact product cards and responsive mobile layout
- Custom stitching and alteration section
- Footer and mobile bottom navigation

Shopify integration:
- Reads product titles, featured images, prices and availability through the Storefront API.
- Uses PUBLIC access token only.
- Product cards open an in-page product detail view with image, title, description, price and variant selector.
- Cart creation and checkout handoff are NOT implemented yet.
- Products must be published/available to the Headless sales channel to appear.

To configure:
1. Find your canonical *.myshopify.com domain in Shopify Admin > Settings > Domains.
2. Copy the PUBLIC access token from the Headless storefront's Storefront API credentials.
3. Add those two values to config.js.
4. Do not put the Private access token in config.js or share it.
5. Host this frontend separately (for example, on a separate hosting project/subdomain). Do not publish it over the existing MR.NOVAA website.

This package does not edit the live Shopify theme, products, inventory, DNS, or store settings.


JavaScript functionality update (v4):
- Shopify product loading up to 100 products
- Product detail view with variant selection
- Product search and category filtering (matches product title/type/tags)
- Wishlist saved in this browser using localStorage
- Shopify cart create/add/remove and checkout redirect
- Cart ID saved in this browser using localStorage

Important: config.js still has blank storeDomain and publicStorefrontToken.
Until those are filled with the canonical myshopify.com domain and PUBLIC Storefront API token,
Shopify products, live cart and checkout cannot be tested. Never put a private token in config.js.
Use a deployed HTTPS host for real Shopify API testing; opening the HTML as content:// may be blocked.
