# MR.NOVAA Men's Fashion — Preview

Independent men's fashion storefront preview for MR.NOVAA.

## Current preview status

- Responsive storefront layout with desktop and mobile navigation.
- Demo catalog with category filtering, sorting, product details, wishlist and a browser-local demo cart.
- Product descriptions, prices and images are sample preview content.
- The size guide is general fit guidance only; verified garment measurements have not been supplied.
- Account sign-in, live inventory, Shopify cart, checkout, payments, order tracking and customer order history are not active in this preview.
- No orders or payments are created by the demo cart.

## Shopify integration — not yet activated

The project has a browser-side configuration file for the Shopify Storefront API. The current page is deliberately in demo mode. Before enabling Shopify, the storefront scripts must be consolidated and tested against the Headless sales channel. Do not treat the current preview cart or sample products as live Shopify functionality.

Use only a **public Storefront API token** in browser code. Never place a Shopify Admin API token, private Storefront token, password, or other secret in this repository.

## Deployment safety

This project is deployed separately through the `demo-preview` GitHub branch. Do not merge or publish it over the existing MR.NOVAA live Shopify theme or primary website without the owner's explicit approval.

## Before launch

1. Replace sample product data with verified Shopify product records.
2. Confirm product publication to the `MR.NOVAA MEN'S FASHION` Headless sales channel.
3. Consolidate duplicate demo/Shopify event handlers into one application flow.
4. Verify variant selection, inventory state, cart mutations and checkout handoff.
5. Add approved product-wise size charts, policies, support contacts and delivery information.
6. Test desktop and mobile layouts, keyboard access, error states and checkout on the separate preview host.
