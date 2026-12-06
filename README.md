# Folio

A private, browser-only portfolio view for Trading 212, Freetrade and
Interactive Investor. Your data is stored in the browser on your own
device. Nothing is uploaded.

## Ways to run it

**1. Quickest: the single file**
Open `dist/folio.html` in Chrome on the tablet. Everything is inside it.

**2. As an installable app (recommended)**
Put the whole folder on any free static host, open the address in Chrome
on the tablet, then menu > Install app / Add to Home screen.

- GitHub Pages: create a repository, upload these files, then
  Settings > Pages > deploy from the main branch.
- Cloudflare Pages: connect the repository, no build command, output
  folder is the repository root.

The host only serves the code. Your transactions never leave your device.
Keep the repository private if you prefer; Pages works with private
repositories on some plans, or use a hard-to-guess name if public.

**3. On a computer**
Run `python3 -m http.server` in this folder and open
`http://localhost:8000`.

## Using it

1. Import tab: choose the CSV files. Pick the account type (ISA, GIA,
   SIPP) if the file name does not say.
2. Holdings tab: type in today's price per share to value each holding.
3. Dividends tab: set your monthly target.
4. Download a backup now and then. Clearing browser data erases Folio.

Try it first with the files in `samples/`. They are made up.

## Holdings files

A holdings download (current positions with market value and book cost)
is also accepted. It sets the starting point for that broker and account,
supplies prices, and any trades dated after it are added on top. It has
no dividend history, so import the transaction history too for income.
US-dollar cost is converted at today's rate, so US gains are approximate.

## What it does not do yet

- No live prices. Prices are typed in (in pounds, not pence).
- Amounts are assumed to be in GBP.
- Average cost only; no tax-year capital gains report.
- Stock splits and share-class changes are not handled; they are
  reported as "not understood" on import.
- Same share at different brokers merges by ISIN, or by ticker where
  another file supplies the ISIN. Otherwise it shows as two lines.

## The import formats need checking

The column layouts were written from knowledge of each broker's export,
not from your real files, and brokers change them. If a file is not
recognised, or rows are reported as not understood, the fix is a few
lines in `js/parsers.js`.

## Development

- `node tests/run.js` runs the parser and maths tests.
- `node build.js` rebuilds `dist/folio.html`.
- Bump `VERSION` in `sw.js` after changing files so installed copies
  update.
