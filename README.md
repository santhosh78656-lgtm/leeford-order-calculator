# Leeford Order Calculator

A single-page order calculator for the Leeford Healthcare retail price list (Oct-Mar 27).
No server, no build step: everything is in `index.html`.

## Features
- Search 1,400+ products by name or composition, filter by category
- Quantity in strips and boxes, editable strip rate and box rate
- Customer details (name, address, contact) with reset
- Discount % and a tax (GST) on/off switch that uses each product's own GST rate
- "Copy as text" order summary
- Orders and customer details are saved in the browser (localStorage)

## Put it online with GitHub Pages
1. Create a new repository on github.com (for example `leeford-order-calculator`).
2. Upload these files (or push this folder, see below).
3. In the repository go to **Settings -> Pages**, set **Source** to `Deploy from a branch`,
   branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/leeford-order-calculator/`.

### Push from a computer with git
```bash
git remote add origin https://github.com/<your-username>/leeford-order-calculator.git
git branch -M main
git push -u origin main
```

## Files
- `index.html`   the whole calculator (the product list is embedded inside it)
- `products.csv` / `products.json`   the same price list in readable form, for checking or editing

## Updating prices
The prices live inside `index.html` in the block
`<script id="product-data" type="application/json"> ... </script>`.
Replace that JSON with the new product list (same fields as `products.json`), commit, and push.
If product numbers (`sno`) change, also change the storage key `leeford_order_calc_v3` in `index.html`
(to `..._v4`) so that old saved orders in people's browsers are cleared.

Rates are retailer rates per pack as printed in the price list; the support belts and braces
are listed before GST. Please confirm against the original price list before invoicing.
