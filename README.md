# Pesa Rewind

**Where did your money go?** Drop in your M-Pesa and I&M Bank PDF statements and get a tap-through, story-style recap of your year, plus a full spending breakdown by category, month and payee.

**Try it:** https://sqaiqru.github.io/pesa-rewind/

## Private by design

- Everything runs in your browser. Your statements are opened on your own device with [pdf.js](https://mozilla.github.io/pdf.js/) and are never uploaded anywhere. There is no server.
- Statement passwords are only used to unlock the files in your open tab. They are not saved, and closing the tab clears everything.
- Nothing is stored between visits.

## What it reads

- Full **M-Pesa statements** (from the MySafaricom app or `*334#`)
- **I&M Bank** monthly e-statements (KES accounts; USD accounts are listed but not counted)

Other banks aren't supported yet.

## What you get

- **Your Rewind:** 14 animated slides covering your total spend, top categories, top places, biggest day, spending habits, fees and your "money personality".
- **The breakdown:** spending by category and by month, your top payees, and every transaction, with search and filters.
- **Fix categories:** move any payee to the right category and everything updates.
- **Your own accounts:** add your other numbers (an Airtel line, other bank accounts) so money moved between your own accounts doesn't count as spending.
- **Copy as CSV** to take the categorised transactions into a spreadsheet.

## How spending is counted

- Transfers between your own accounts are left out: bank to your M-Pesa, M-Pesa to your bank paybill, and transfers to your own name.
- Savings and investments (M-Shwari, Saccos, unit trusts and similar) are shown separately, not as spending.
- Categories are a best guess from payee names, so check the big ones under "Fix categories".

## Running it yourself

It's a single self-contained `index.html`. Open it in a browser, or host it on any static host. It loads pdf.js from cdnjs and the Figtree font from Google Fonts.
