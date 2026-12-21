# CARTWISE v1.0
Personal shopping and grocery tracker. Static, local-first web app; no API keys or backend.

## Deploy
Create a public GitHub repository named `cartwise`, initialize with README, upload the contents of this folder to the root of `main` (replace the default README if desired). Enable Settings > Pages > Deploy from a branch > main > / (root) > Save. On iPhone, open the published HTTPS URL in Safari and use Share > Add to Home Screen.

## Use
- Home: budget remaining, estimated list totals, pantry date reminders.
- Shop: quantities, estimated package prices, category sorting, checkout selected items with actual receipt total.
- Pantry: inventory and package dates, restock to list.
- Stores: manually entered prices, comparable unit rates and price history. No live retailer feeds.
- Budget: weekly (Monday–Sunday) and monthly budgets, shopping history and repeat lists.
- Settings: export or restore JSON backup. Local records may be lost if browser data is cleared; never commit your backups to a public repository.

## Test after deployment
Add an item, check it off, check out at a different receipt total, verify the budget and repeat list. Compare 16 oz vs 2 lb, record store prices, update pantry dates, export/restore a backup, reload and test offline. Test installation on the actual iPhone.
