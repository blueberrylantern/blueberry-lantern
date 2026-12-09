# Blueberry Lantern — editable website

A custom responsive storefront inspired by the supplied cream-and-navy coastal bakery designs. This is a source-code starter for a Node.js host, **not a Square Online import or a currently published store**. All source files are editable. The owner dashboard edits the brand, page text, photos, colors, products, dates, FAQs and ordering settings; navigation labels and layout can be changed in the source. Images are separately replaceable and are temporary crops from the supplied mockups, not final high-resolution assets or actual bakery photographs.

## Try the website without a server
Open `Blueberry-Lantern-Editable-Preview.html` (provided separately) in a desktop web browser. If your phone previews it as a document, use a desktop browser instead. Navigate using the top menu. Select Menu / Products and add an item, then Order Online. Demo checkout never sends a real order or charges a card. Select **Edit website** in the footer. Expand Brand, Pages, Products, Events or Settings. Edit values, upload a replacement photo (JPG/PNG/WebP/GIF under 3 MB), then select Save changes. Changes are local to your browser. Export content to save a portable JSON backup; import it to the hosted dashboard later. Local storage limits vary; resize photos to about 1200 px and under 300 KB for best results.

## Run the hosted edition locally
Requires Node.js 22+; no packages to install. Unzip this archive. In the extracted directory, run:

macOS/Linux:
```
OWNER_PASSWORD='choose-a-long-unique-password' node server.js
```
Windows PowerShell:
```
$env:OWNER_PASSWORD='choose-a-long-unique-password'
node server.js
```
Open http://127.0.0.1:3000. Select Owner login in the footer or go to http://127.0.0.1:3000/#editor. The owner password must be at least 12 characters. This local installation is for development only. Products and ordering are disabled by default. Your content and order records are stored in private-data (outside public). Back up this directory securely. On a live host, set DATA_DIR to a persistent private volume. Only run one server instance with this simple JSON-file persistence layer.

## Publish to your domain
1. Choose a Node.js-capable hosting provider with persistent disk and HTTPS, e.g. a managed Node web service or a VPS with an HTTPS reverse proxy. Do not use a static-only host for the live backend. Set the start command to `node server.js`, HOST=0.0.0.0, and PORT to the hosting provider's assigned port. Set DATA_DIR and OWNER_PASSWORD privately. Do not store your password or Square token in public files. Set PUBLIC_URL to the final HTTPS origin (e.g. https://www.blueberrylantern.com).
2. Add the custom domain at the host. Sign in to GoDaddy DNS and enter the specific records your host provides. Keep unrelated email/MX records unchanged. Configure both www and the root domain (redirect one to the canonical site), enable HTTPS and verify it works. No domain transfer is required.
3. Sign in to the owner dashboard and replace the mockup images, add final approved product prices/ingredients/allergens, actual contact info, market events and policies. Leave Orders Open off until ready. Import offline content if applicable. Enable individual products only when approved. Check cottage-food eligibility and labeling, tax treatment, service area and pickup logistics before accepting orders.

## Square checkout (server-side integration, NOT yet live-tested)
Create a Square developer application at https://developer.squareup.com/apps. Start with Sandbox credentials. Set private environment variables:
- SQUARE_ENV=sandbox (default); set production only after testing.
- SQUARE_TOKEN=your private Square access token
- SQUARE_LOCATION=the matching location ID
- PUBLIC_URL=https://your-HTTPS-test-domain
- OWNER_PASSWORD=your private long password
- DATA_DIR=private persistent directory

The server calls Square CreatePaymentLink with server-priced line items and an order-specific reference; customers enter payment data on Square's hosted checkout, not on this website. The redirect shows payment status only after the server verifies completed payments for the matching Square order and amount. Owner dashboard > View orders > Refresh payment status reconciles up to the latest 50 unpaid orders; verify payment in Square before fulfillment. Sandbox and production records are kept distinct by environment; use separate DATA_DIR values. Square credentials were unavailable so no real/sandbox transaction has been exercised. See https://developer.squareup.com/docs/checkout-api/square-order-checkout and https://developer.squareup.com/reference/square/checkout-api/CreatePaymentLink.

## Launch requirements and limitations
- This is a working starter implementation, not an audited production service. Before launch, test sandbox checkout, successful/failed/abandoned payments, duplicated submissions, refunds, mobile browsers, accessibility, owner account and data backups. Add verified Square webhooks and robust reconciliation, checkout idempotency/retry handling, inventory and capacity reservations, privacy policy and order notifications. Refunds are managed through Square, not this dashboard.
- Requested pickup dates are not confirmed appointment slots. Staff must confirm orders and production capacity. Delivery is quote-first only; the exact mileage formula is not automatically calculated or charged, and direct delivery checkout is not implemented. The site defaults to pickup. Missouri location is self-attested, not independently verified. Tax is a manually configured flat percentage and must be verified with a tax professional; it is included as a separate line item in the checkout. No shipping, newsletter or custom-order form at launch.
- Offline preview uses sample prices and images; no customer information is saved during demo checkout. Live order records include contact details; access is password-protected, stored outside the public folder. Use HTTPS, secure backups, a strong private password, rate limiting at the host, and review privacy/security before collecting personal information. Sessions are held in memory and reset on server restart.
- The dashboard edits the supplied content model, not arbitrary drag-and-drop layouts; edit HTML/CSS/JS for structural changes. Replace low-resolution placeholder artwork with original logo and product photos before going live.

## Files
- public/index.html — layout and CSS, including desktop/mobile styles
- public/content.js — initial editable content and sample menu
- public/app.js — customer pages, shopping basket, checkout and owner dashboard
- public/assets/ — individual, replaceable mockup image crops
- server.js — content persistence, authentication, checkout integration and order records

### Babcia’s Favorites heading
The Babcia’s Favorites page uses the supplied transparent WebP sticker in place of the main text heading. To replace it, open Website Editor → Pages → Babcia → Title Image. Clear the image field to restore the text heading. The navigation label remains text. Previously saved content receives the new image field automatically if it does not already exist.
