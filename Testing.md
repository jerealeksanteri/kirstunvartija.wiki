# Testing

The tests are [Vitest](https://vitest.dev) unit tests in a node environment. They cover all of `src/domain/` (every rule on these wiki pages), the routing, the guide's Markdown rendering, and the documentation itself. The DOM views are not unit-tested; check UI changes in the running app (see [Build and release](Build-and-Release#development)).

## Running

```sh
npm test                     # vitest run: every src/**/*.test.ts once
npm run test:watch           # re-runs on change
npx vitest run src/domain/bookkeeping/reconcile.test.ts   # one file
npx vitest run -t "saldo"    # tests whose name matches
npm run typecheck            # tsc --noEmit (strict, noUncheckedIndexedAccess)
npm run build                # typecheck + production build
```

A change is ready when `npm run typecheck && npm test && npm run build` passes. [CI](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/.github/workflows/ci.yml) runs exactly these on every push to `main` and every pull request (Node 24, `npm ci`). The release workflow runs typecheck and tests again before building.

The Vitest configuration is in [`vite.config.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/vite.config.ts) (`include: ['src/**/*.test.ts']`, `environment: 'node'`). Tests import Markdown and images through Vite (`?raw`, `import.meta.glob`), not through Node's file system.

## What each test file covers

### Bookkeeper's Helper (`src/domain/bookkeeping/`)

| File | Covers |
|---|---|
| `csv.test.ts` | UTF-8 with BOM and `,`; Windows-1252; quoted commas, `""` and line breaks; byte ranges that slice back to each record; a last record without a terminator; column matching (case, spaces, BOM) and missing columns |
| `values.test.ts` | Amounts in [OP](Glossary#op) and MobilePay form, rejecting anything else; Finnish and ISO dates, rejecting impossible ones; display and clipboard formatting |
| `settings.test.ts` | The documented defaults; reading the sales point and date from a reference; a bad stored pattern never throws; comparison keys; validation of every field, duplicate type names; tolerant parsing field by field |
| `statement.test.ts` | Recognising a payout (also with the payer `VIPPS AS`), suspect rows (unknown payer, other explanation), ordinary rows, the outgoing payment to Vipps MobilePay, the date range, a statement without rows, errors with line numbers, missing columns |
| `report.test.ts` | Source and byte range per row; `Viesti` required with the download instruction; other missing columns first; type mapping (case-insensitive, trimmed); decimal point and quoted fields; payout reference and date; several sales points per file; errors with line numbers; name and phone never exposed; the de-duplication key |
| `settlements.test.ts` | Daily, weekly and monthly payouts with the same logic; newest-first files; a slice that chains both ways (ordered by date, or an error); a broken chain and its row; a gap between files for one sales point only; a report starting mid-period; negative-saldo days rolling into the next settlement; top-up, credit note, correction and unknown rows inside a settlement; sum mismatch; the open period at the end; overlapping files and duplicates; combined plus separate files; fees counted once |
| `reconcile.test.ts` | Matching by reference; exactly the settlements on the statement; missing, difference, check and incomplete statuses; the voucher always balancing; unknown types; the reference split and its absence; refunds each on their own line; Link Generator names; the cross-year weekly settlement split per row; unpaid rows; top-up and unknown-type notes; fees from `Palkkiot vähennetty` only; suspects |
| `clean.test.ts` | Removing only the given records; a missing final newline; nothing removed; BOM and blank lines; the file name |
| `attachment.test.ts` | Header and rows byte for byte; newest-first order kept; a combined report filtered; overlapping reports; files without a final newline; LF and CRLF seams; the unterminated row's own line ending; mixed headers refused; the file name; name and phone copied |
| `index.test.ts` | File kind detection; a whole month end to end; duplicates; a second statement; unknown files; missing-column lists; the outgoing Vipps payment kept; every gate condition ([Download gate](Download-Gate#tests)); a statement without MobilePay rows; notices; a multi-month statement; attachments per sales point, their sums, the cross-year case, index alignment, none while the gate is closed, the format error |
| `fixtures.test.ts` | The fixture builders themselves: a consistent ledger, the reference, carrying a non-positive saldo, Windows-1252 with CRLF, omitted columns and newest-first |

### The rest

| File | Covers |
|---|---|
| `src/domain/amount.test.ts`, `reference.test.ts`, `iban.test.ts`, `payment.test.ts`, `template.test.ts`, `instructions.test.ts`, `format.test.ts` | The Link Generator: amounts, the 7-3-1 reference check digit, IBAN and BIC, the payment URL, the instruction template engine, the default instructions, formatting |
| `src/domain/settings.test.ts` | Settings validation; the settings file round trip, version 2 with bookkeeping, version 1 getting the defaults, files of the predecessor app, rejecting non-settings |
| `src/routing.test.ts` | Hash → route, including `#/ohje/<id>` |
| `src/ui/help/render.test.ts` | GitHub-compatible heading slugs; link, image and blockquote rendering; the table of contents; `APP_VERSION` equals `package.json` |
| `src/docs.test.ts` | The documentation, see below |

## The documentation test

[`src/docs.test.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/docs.test.ts) keeps the user guide and this wiki in step with the app.

- **`covers every user-facing message`:** every fragment in `MESSAGES` must appear in `docs/kayttoohje.md`. The list holds a stable fragment of every message the app shows (blocks, warnings, notices, field errors, error toasts). It does not discover new messages by itself; adding the fragment is part of adding a message ([Development](Development#user-facing-messages)).
- **The guide's structure:** it opens with "Miksi tämä sovellus on olemassa?" and the "Käytä omalla harkinnalla" notice (a blockquote that links to the Issues page and the licence).
- **The guide's links and images:** every `(#id)` link matches a heading slug, every image is an existing `../public/ohje/*.png`, and the tool sections `link-generator` and `bookkeepers-helper` exist (the app links to them).
- **The wiki:**
  - exactly the planned pages exist, and `Home.md` starts with the overwrite warning;
  - every `Page.md` / `Page.md#anchor` / `#anchor` link resolves to a page and a heading slug, and every `images/…` file exists;
  - every link to `https://github.com/jerealeksanteri/mobilepay-helper/blob/main/<path>` (or `tree/main`) names a file or folder that exists, so source links do not rot silently;
  - the sidebar lists every page;
  - on every page except the Glossary and the sidebar, the first mention of each [Glossary](Glossary) term (outside headings and code) is a link to that term.
- **No real-looking data** in the guide or the wiki: every isolated run of 5–6 digits must be 12345, 23456 or 34567, and the only IBAN is the test IBAN `FI21 1234 5600 0007 85`. Write amounts with a decimal comma and dates with dots so they never look like a sales point number.

## The wiki link rewrite

[`scripts/wiki-links.test.sh`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/scripts/wiki-links.test.sh) checks [`scripts/wiki-links.sh`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/scripts/wiki-links.sh), which turns `Page.md` and `Page.md#anchor` links into wiki links and leaves absolute, `mailto:`, `images/` and in-page links alone. Run it with `bash scripts/wiki-links.test.sh`. The wiki workflow runs it before every publish.

## Fixtures

[`src/domain/bookkeeping/fixtures.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/bookkeeping/fixtures.ts) builds files as bytes, with invented data only:

- `opCsv(rows, { eol, encoding, trailingEol })`: an OP statement with the ten columns, `;`-separated, optionally CRLF, Windows-1252 or without a final newline.
- `mpCsv(rows, { bom, newestFirst, quoteAll, omit })`: a MobilePay report with the 21 columns, `,`-separated, RFC 4180 quoting where needed; options for a BOM, reversed order, quoting every field and leaving columns out (for example `Viesti`).
- `ledger(salesPoint, days, { name, payoutEvery })`: a consistent ledger: each day's sales, refunds and extra rows, one fee row per day (30 cents per sale), and a payout after every `payoutEvery` days when the balance is positive (otherwise after the next day that ends positive). Every row has a correct `Saldo`. The customer is always "Testi Asiakas".
- `mobilePayRef(salesPoint, isoDate)`: the default reference in its report form and its grouped bank form (with a fixed check digit, since nothing validates it).

Use only the sales points 12345, 23456 and 34567 in tests and fixtures.

## Help fixtures and the guide's screenshots

The screenshots in [`public/ohje/`](https://github.com/jerealeksanteri/mobilepay-helper/tree/main/public/ohje) are made from invented files, so they can be retaken whenever the UI changes.

`npm run help:fixtures -- [out-dir]` runs [`scripts/help-fixtures.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/scripts/help-fixtures.ts) with `tsx` and writes three files to `out-dir` (default `./help-fixtures/`, which is git-ignored; never commit it):

- `tiliote.csv`: a December 2026 statement with the payouts of three sales points (12345 Tapahtumat and 23456 Kioski weekly, 34567 Jäsenmaksut every two weeks) and a few ordinary rows;
- `mobilepay-raportti.csv`: one combined report starting eight days before December, so December's first settlements are complete;
- `mobilepay-raportti-kesken.csv`: the same, but sales point 12345 starts on 4 December, so its first December settlement is incomplete and the download is blocked.

The script is not covered by `npm run typecheck` (`tsconfig.json` includes only `src`); `tsx` strips its types without checking them.

To retake the screenshots:

1. Run `npm run help:fixtures` and `npm run dev`.
2. In a clean browser profile (empty `localStorage`), complete the first-launch setup with: name "Esimerkkiyhdistys ry", IBAN `FI21 1234 5600 0007 85`, sales points 12345 "Tapahtumat", 23456 "Kioski" and 34567 "Jäsenmaksut". Choose the light theme.
3. Use a 1280 px wide viewport and take the screenshots the guide uses: `aloitusvalikko.png` (start menu), `asetukset.png` (settings), `link-generator.png`, `kirjanpito-tiedostot.png` (after dropping `tiliote.csv` and `mobilepay-raportti.csv`), `kirjanpito-yhteenveto.png` (summary), `kirjanpito-myyntipaikka.png` (a sales point card), and `kirjanpito-estetty.png` (with `mobilepay-raportti-kesken.csv` instead).
4. Keep each PNG at most 1280 px wide and ideally under 200 KB. Crop by sizing the viewport to the area you want: `sips -c` crops around the centre and ignores `--cropOffset`. `sips -Z 1280 <file>` scales down.
5. Look at every image before committing: the tests check the Markdown for real-looking numbers, not the pixels.

**Playwright caveat.** If you drive the browser with the Playwright MCP server (as the current screenshots were made), it writes files only inside its allowed roots, which need not include your working copy or worktree; the screenshots landed in a `.playwright-mcp/` folder elsewhere. Save them there and copy them into `public/ohje/`. `.playwright-mcp/` is git-ignored; do not commit it, and delete stray copies afterwards.
