# TRC Shop Book

A mobile-friendly bookkeeping app for small shops. Track stock, record sales and expenses, and see the day’s net profit. Amounts are in Zambian kwacha (K).

## Features

- Email login with password reset
- Stock with low-stock warnings and restocking
- Sales and expense records
- Daily totals and best sellers
- A view-only Google spreadsheet for each shop
- Subscription expiry that blocks new records

## Built with

- HTML, CSS and JavaScript in one file, with no build step
- [Supabase](https://supabase.com) for login and data, protected by row level security
- Google Apps Script for spreadsheet sync

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The web app |
| `shopbook-sync.gs` | Apps Script that fills each shop’s spreadsheet |

## Setup

The database schema is not included in this repository. To run your own copy, you need a Supabase project with:

- Tables: `businesses`, `business_members`, `products`, `sales`, `expenses`
- A `product_stock` view and a `create_business` function
- Row level security that limits each user to their own shop, and blocks users from editing `paid_until`

Then:

1. Put your Supabase URL and **publishable** key in `index.html` and `shopbook-sync.gs`. Never commit a secret or service role key.
2. Make a spreadsheet template with `Settings`, `Stock`, `Sales` and `Expenses` tabs, and set its ID as `TEMPLATE_ID` in the script.
3. Create an Apps Script project, paste in the script and run `authorize`.
4. Deploy it as a web app that executes as you, with access set to Anyone. The script checks each user’s Supabase login.
5. Set `SYNC_URL` in `index.html` to the web app address.
6. Host `index.html` on any static host, such as GitHub Pages.
7. Add the site’s address to the allowed redirect URLs in Supabase.

## Limitations

- An internet connection is required.
- Debts and shopping lists are not yet in the app.
